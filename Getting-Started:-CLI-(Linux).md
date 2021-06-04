## Prerequisites

### Install build tools

- [Compiler requirements](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Requirements)
- for Debian/Ubuntu: (`sudo`) `apt install make gcc g++ gdb`
- for CentOS/Fedora: (`sudo`) `yum install make gcc gcc-c++ gdb`

### Install CMake

KENS requires CMake 3.11 or higher.

- for recent Linux distros (Debian 10, Ubuntu 20.04, CentOS 8, Fedora 26, or later)
  - for Debian/Ubuntu: (`sudo`) `apt install cmake`
  - for CentOS/Fedora: (`sudo`) `yum install cmake`
- for old Linux distros
  - for Debian: [Debian backports](https://backports.debian.org)
  - for Ubuntu: [Kitware APT](https://apt.kitware.com)
  - for CentOS: [Kitware homepage](https://cmake.org/download/)


## Build

1. Download and extract [latest version](https://github.com/ANLAB-KAIST/KENSv3/archive/master.zip).
2. Open terminal and go to the extracted directory
3. Prepare build files
```bash
$ cmake -B build .
```
4. Move to build directory
```bash
$ cd build
```
5. Build
```
$ make -j$(nproc)
```

## Test

- Running parts
```bash
$ ./app/kens/kens-part1
$ ./app/kens/kens-part2
$ ./app/kens/kens-part3
$ ./app/kens/kens-part4
$ ./app/kens/kens-part1-unreliable
$ ./app/kens/kens-part2-unreliable
$ ./app/kens/kens-part3-unreliable
$ ./app/kens/kens-part4-unreliable
$ ./app/routing/routing-all
```

- Running prebuilt solutions
```bash
$ ./app/kens/kens-part1-run-solution 
$ ./app/kens/kens-part2-run-solution 
$ ./app/kens/kens-part3-run-solution 
$ ./app/kens/kens-part4-run-solution 
$ ./app/kens/kens-part1-unreliable-run-solution 
$ ./app/kens/kens-part2-unreliable-run-solution 
$ ./app/kens/kens-part3-unreliable-run-solution 
$ ./app/kens/kens-part4-unreliable-run-solution 
```

## Troubleshooting

### Specifying compiler

Some environments need to specify compiler to build KENS. You can set compilers like below.

#### Using GCC
 
```bash
$ cmake -B build . -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
```

#### Using Clang

```bash
$ cmake -B build . -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
```


#### Using [Ninja](https://ninja-build.org) Build
 
```bash
$ cmake -B build . -G "Ninja"
```


