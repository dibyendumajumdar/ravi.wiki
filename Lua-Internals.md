#Lua Internals

As I learn more about Lua internals I will make notes here.

## Stack
There are two stacks.
The `Callinfo` stack tracks activation frames.
There is the secondary stack `L->stack` that is just an array of `TValue` objects. The callinfo objects index into this array. Registers are basically slots in the `L->stack` array.

When a function is called - the stack is setup as follows:
function reference -> parameters -> registers -> top

So top is just past the registers needed by the function. 
The number of registers is determined based on locals and temporaries.

The base of the stack is set to just past the function reference - i.e. on the first parameter or register.
All register addressing is done as offset from base - so `R(0)` is at `base+0` on the stack. 

See http://homepages.dcc.ufmg.br/~anolan/research/luanua:start.

## Parsing and Code Generation
* The parser is in [lparser.c](http://www.lua.org/source/5.2/lparser.c.html)
* The code generator is in both above and [lcode.c](http://www.lua.org/source/5.2/lcode.c.html)

The parser and code generator are arguably the most complex piece in the whole of Lua. The parser is one-pass - and generates code as it parses. That is, there is no AST build phase. This is primarily for efficiency it seems. The parser uses data structures on the stack - there are no heap allocated structures. Where needed the C stack itself is used to build structures - for example, as the assignment statement is parsed, there is recursion, and a stack based structure is built that links to structures in the call stack. 

The main object used by the parser is the `struct expdesc`:

```
typedef struct expdesc {
  expkind k;
  union {
    struct {  /* for indexed variables (VINDEXED) */
      short idx;  /* index (R/K) */
      lu_byte t;  /* table (register or upvalue) */
      lu_byte vt;  /* whether 't' is register (VLOCAL) or upvalue (VUPVAL) */
    } ind;
    int info;  /* for generic use */
    lua_Number nval;  /* for VKFLT */
    lua_Integer ival;    /* for VKINT */
  } u;
  int t;  /* patch list of 'exit when true' */
  int f;  /* patch list of 'exit when false' */
  int ravi_type; /* RAVI change: type of the expression if known, else LUA_TNONE */
} expdesc;
```

The code is somewhat hard to follow as the `expdesc` objects go through various states and are also reused when needed. 

As the parser generates code while parsing it needs to go back and patch the generated instructions when it has more information. For example when a function call is parsed the parser assumes that only 1 value is expected to be returned - but later this is patched when more information is available. The most common example is when the register where the value will be stored (operand A) is not known - in this case the parser later on updates this operand in the instruction. I believe jump statements have similar mechanics - however I have not yet gone through the details of these instructions.

## State Transitions

The state transitions for `expdesc` structure are as follows:

expkind            | Description                            | State Transitions 
------------------ | ---------------------------------------| -----------------
`VVOID`              | This is used to indicate the lack of value - e.g. function call with no arguments, the rhs of local variable declaration, and empty table constructor  | None
`VRELOCABLE`         | This is used to indicate that the result from expression needs to be set to a register. The operation that created the expression is referenced by the `u.info` parameter which contains an offset into the `code` of the function that is being compiled. So you can access this instruction by calling `getcode(FuncState *, expdesc *)`. The operations that result in a `VRELOCABLE` object include `OP_CLOSURE`, `OP_NEWTABLE`, `OP_GETUPVAL`, `OP_GETTABUP`, `OP_GETTABLE`, `OP_NOT`, and code for binary and unary expressions that produce values (arithmetic operations, bitwise operations, concat, length). The associated code instruction has operand `A` unset (defaulted to 0) - this the `VRELOCABLE` expression must be later transitioned to `VNONRELOC` state when the register is set. | In terms of transitions the following expression kinds convert to `VRELOCABLE`: `VVARARG`, `VUPVAL` (`OP_GETUPVAL`), `VINDEXED` (`OP_GETTABUP` or `OP_GETTABLE`). And following expression states can result from a `VRELOCABLE` expression: `VNONRELOC` which means that the result register in the instruction operand A has been set.  
`VNONRELOC` | This state indicates that the output or result register has been set. The register is referenced in `u.info` parameter. Once set the register cannot be changed for this expression - subsequent operations involving this expression can refer to the register to obtain the result value. | As for transitions, the `VNONELOC` state results from `VRELOCABLE` after a register is assigned to the operation referenced by `VRELOCABLE`. Also a `VCALL` expression transitions to `VNONRELOC` expression - `u.info` is set to the operand `A` of the associated call instruction. `VLOCAL`, `VNIL`, `VTRUE`, `VFALSE`, `VK`, `VKINT`, `VKFLT` and `VJMP` expressions transition to `VNONRELOC`.
`VLOCAL` | This is used when referencing local variables. `u.info` is set to the local variable's register. | The `VLOCAL` expression may transition to `VNONRELOC` although this doesn't change the `u.info` parameter.
`VCALL` | This results from a function call. The `OP_CALL` instruction is referenced by `u.info` parameter and may be retrieved by calling `getcode(FuncState *, expdesc *)`. The `OP_CALL` instruction gets changed to `OP_TAILCALL` if the function call expression is the value of a `RETURN` statement. The instructions operand `C` gets updated when it is known the number of expected results from the function call. | In terms of transitions, the `VCALL` expression transitions to `VNONRELOC`. When this happens the result register in `VNONRELOC` (`u.info`) is set to the operand `A` in the `OP_CALL` instruction.
`VINDEXED` | This expression represents a table access. The `u.ind.t` parameter is set to the register or upvalue? that holds the table, the `u.ind.idx` is set to the register or constant that is the key, and `u.ind.vt` is either `VLOCAL` or `VUPVAL`. | The `VINDEXED` expression transitions to `VRELOCABLE`. When this happens the `u.info` is set to the offset of the code that contains the opcode `OP_GETTABUP` if `u.ind.vt` was `VUPVAL` or `OP_GETTABLE` if `u.ind.vt` was `VLOCAL`.

## Examples of Parsing

#### example 1 

We investigate the simple code chunk below:

```
local i,j; j = i*j+i
``` 

The compiler allocates following local registers, constants and upvalues,

```
constants (0) for 0000007428FED950:
locals (2) for 0000007428FED950:
        0       i       2       5
        1       j       2       5
upvalues (1) for 0000007428FED950:
        0       _ENV    1       0
```

Some of the parse steps are highlighted below.

Reference to variable `i` which is located in register `0`. The `p` here is the pointer address of `expdesc` object so you can see how the same object evolves.
```
{p=0000007428E1F170, k=VLOCAL, register=0}
```

Reference to variable `j` located in register `1`.
```
{p=0000007428E1F078, k=VLOCAL, register=1}
```

Now the MUL operator is applied so we get following. Note that the previously `VLOCAL` expression for `i` is now `VNONRELOC`.  

```
{p=0000007428E1F170, k=VNONRELOC, register=0} MUL {p=0000007428E1F078, k=VLOCAL, register=1}
```

Next code gets generated for the `MUL` operator and we can see that first expression is replaced by a `VRELOCABLE` expression. Note also that the `MUL` operator is encoded in the `VRELOCABLE` expression as instruction `1` which is decoded below. 

```
{p=0000007428E1F170, k=VRELOCABLE, pc=1, instruction=(MUL A=0 B=0 C=1)}
```

Now a reference to `i` is again required:

```
{p=0000007428E1F078, k=VLOCAL, register=0}
```

And the `ADD` operator must be applied to the result of the `MUL` operator and above. Notice that a temporary register `2` has been allocated to hold the result of the `MUL` operator, and also notice that as a result the `VRELOCABLE` has now changed to `VNONRELOC`.

```
{p=0000007428E1F170, k=VNONRELOC, register=2} ADD {p=0000007428E1F078, k=VLOCAL, register=0}
```

Next the result of the `ADD` expression gets encoded similarly to `MUL` earlier. As this is a `VRELOCABLE` expression it will be later on assigned a result register.
```
{p=0000007428E1F170, k=VRELOCABLE, pc=2, instruction=(ADD A=0 B=2 C=0)}
```

Eventually above gets assigned a result register and becomes `VNONRELOC` (not shown here) - and so the final generated code looks like below.

```
main <(string):0,0> (4 instructions at 0000007428FED950)
0+ params, 3 slots, 1 upvalue, 2 locals, 0 constants, 0 functions
        1       [1]     LOADNIL         0 1
        2       [1]     MUL             2 0 1
        3       [1]     ADD             1 2 0
        4       [1]     RETURN          0 1
```

## Links

* [(MP) Lua Code Reading Order](http://www.reddit.com/comments/63hth/ask_reddit_which_oss_codebases_out_there_are_so/c02pxbp)
* [(RL) Registers allocation and GC](http://lua-users.org/lists/lua-l/2013-02/msg00075.html)
* [(MP) LuaJIT interpreter optmisations](http://www.reddit.com/r/programming/comments/badl2/luajit_2_beta_3_is_out_support_both_x32_x64/c0lrus0)
* [(MP) Performance of Switch Based Dispatch](http://lua-users.org/lists/lua-l/2011-02/msg00742.html)
* [(MP) Challenges for static compilation of dynamic langauges](http://lua-users.org/lists/lua-l/2009-06/msg00071.html)
* [(MP) VM Internals (bytecode format)](http://lua-users.org/lists/lua-l/2008-07/msg00651.html)
* [(RL) Upvalues in closures](http://lua-users.org/lists/lua-l/2008-09/msg00076.html)
* [(LHF) Lua bytecode dump format](http://lua-users.org/lists/lua-l/2006-06/msg00205.html)
* [(MP) Register VM and sliding stack window](http://lua-users.org/lists/lua-l/2005-01/msg00628.html)
* [(KHM) No Frills Introduction to Lua 5.1 VM Instructions](http://luaforge.net/docman/83/98/ANoFrillsIntroToLua51VMInstructions.pdf)