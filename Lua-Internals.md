#Lua Internals

As I learn more about Lua internals I will make notes here.

## Stack
There are two stacks.
The `Callinfo` stack tracks activation frames.
There is the secondary stack `L->stack` that is just an array of `TValue*`. The callinfo objects index into this array.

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

## Links

* [(MP) Lua Code Reading Order](http://www.reddit.com/comments/63hth/ask_reddit_which_oss_codebases_out_there_are_so/c02pxbp)
* [(RL) Registers allocation and GC](http://lua-users.org/lists/lua-l/2013-02/msg00075.html)
* [(MP) LuaJIT interpreter optmisations](http://www.reddit.com/r/programming/comments/badl2/luajit_2_beta_3_is_out_support_both_x32_x64/c0lrus0)
* [(MP) Performance of Switch Based Dispatch](http://lua-users.org/lists/lua-l/2011-02/msg00742.html)
* [(MP) Challenges for static compilation of dynamic langauges](http://lua-users.org/lists/lua-l/2009-06/msg00071.html)
* [(MP) VM Internals (bytecode format)](http://lua-users.org/lists/lua-l/2008-07/msg00651.html)
* [(RL) Upvalues in closures](http://lua-users.org/lists/lua-l/2008-09/msg00076.html)
* [(LHF) Lua bytecode dump format](http://lua-users.org/lists/lua-l/2006-06/msg00205.html)