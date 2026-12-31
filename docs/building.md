# Build guide

## Windows

Tested with TDM-GCC 10.3 and Git Bash. The command for each project is in the [README](../README.md#building).

### NTL 11.6.0

Build it once:

```bash
curl -LO https://libntl.org/WinNTL-11_6_0.zip
unzip WinNTL-11_6_0.zip && cd WinNTL-11_6_0
mkdir obj
for f in src/*.cpp; do g++ -std=c++17 -O2 -Iinclude -c "$f" -o "obj/$(basename "$f" .cpp).o"; done
ar rcs libntl.a obj/*.o
export NTL="$PWD"
```

Compile the NTL projects with `-std=c++14`: with C++17, `std::byte` clashes with the Windows headers.

### CMake

In a folder with a `CMakeLists.txt`:

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

The `build/` folder is ignored by Git. The NTL projects and `control-1` and `scytale` have no CMake file.

## Linux and macOS

**Not tested.** Projects without the Windows mark may build with `g++ -std=c++17 *.cpp -o program`
(older code can need extra standard headers).

`research/modular-exponentiation` and `research/gcd-and-bezout` do not use `windows.h`. With NTL installed
(for example the `libntl-dev` package on Debian or Ubuntu), try `g++ -std=c++14 main.cpp -lntl -o program`.

The projects marked Windows depend on `windows.h` and `psapi` and do not build on these systems without
code changes.
