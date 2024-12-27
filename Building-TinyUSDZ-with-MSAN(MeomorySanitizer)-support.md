W.I.P.

Building MSAN(MemorySanitizer) requires compiling all source code with msan support, including C++ STL(libcxx).

## Requirements

* clang(17 or later required. Otherwise libcxx cannot be compiled(at least for llvm v19.1.0))
* llvm runtime source codes(libcxx, libcxxabi, libunwind)
  * 19.1.0

## References

* https://stackoverflow.com/questions/56454026/building-libc-with-memorysanitizer-instrumentation-fails-due-to-memorysanitize
* https://reviews.llvm.org/D112724

## Install clang(17 or later)

Install clang. In ubuntu you may be able to install clang by

```
$ sudo apt install clang-18 libclang-18-dev
```

## Build libcxx

Handy build script is provided.

```
$ cd <tinyusdz-repo>
$ ./scripts/build_libcxx_msan.sh
```

### Details of the script.

Checkout llvm-project source code(version 19.1.0)

```
git clone --depth=1 https://github.com/llvm/llvm-project -b llvmorg-19.1.0
```

Bootstrap libcxx, libcxxabi and libunwind
(Specify which runtime module to build through `LLVM_ENABLE_RUNTIMES`)

```
CXX=clang++-18 CC=clang-18 cmake -G Ninja -B ${build_dir} -S llvm-project/runtimes/ -DLLVM_ENABLE_RUNTIMES="libcxx;libcxxabi;libunwind" -DLLVM_USE_SANITIZER=Memory -DCMAKE_BUILD_TYPE=Release
```
