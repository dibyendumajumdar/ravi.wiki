### GCC 5.1

    ../gcc-5.1.0/configure --prefix=/home/dylan/local --enable-host-shared --enable-languages=jit --disable-bootstrap --disable-multilib


### Cmake build examples

cmake -DCMAKE_INSTALL_PREFIX=c:\LLVM -DLLVM_TARGETS_TO_BUILD="X86" -G "Visual Studio 12 Win64" ..

cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Users/dylan/LLVM -DLLVM_TARGETS_TO_BUILD="X86" ..
