Welcome to the ccls wiki!

Build issues I faced when following the instructions on my Ubuntu 22.04 i9 machine from:
https://github.com/MaskRay/ccls/wiki/Build

Solution:
`sudo apt install g++-12 libstdc++-12-dev

export CXXFLAGS="-stdlib=libstdc++ -I/usr/include/c++/12 -I/usr/include/x86_64-linux-gnu/c++/12"

cmake -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang \
-DLLVM_DIR=/usr/lib/llvm-18/cmake \
-DCMAKE_CXX_FLAGS="-stdlib=libc++ -I/usr/include/c++/v1" \
-DCMAKE_BUILD_TYPE=Release .

export LDFLAGS="-L/usr/lib/gcc/x86_64-linux-gnu/12 -lstdc++"

cmake -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang \
-DLLVM_DIR=/usr/lib/llvm-18/cmake \
-DCMAKE_CXX_FLAGS="$CXXFLAGS" \
-DCMAKE_EXE_LINKER_FLAGS="$LDFLAGS" \
-DCMAKE_BUILD_TYPE=Release .

make clean
make

`

