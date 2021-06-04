> **Disclaimer**
>
> KENS under Windows native environment is unstable. Please, test your source codes in a different environment before submitting.

## Prerequisites

- Install [Visual Studio 2019](https://visualstudio.microsoft.com/vs/). Other versions are not tested.
- Install "Desktop development with C++" workload using Visual Studio Installer.
- Install [CMake](https://cmake.org/download/)

## Build

1. Download and extract [latest version](https://github.com/ANLAB-KAIST/KENSv3/archive/master.zip).
2. Open `cmd` and go to the extracted directory
3. Prepare build files or use [CMake GUI](https://cmake.org/runningcmake/)
```cmd
$ cmake -B build .
```
4. Move to build directory
```cmd
$ cd build
```
5. Build
```
$ cmake --build .
```

## Test

- Running parts
```cmd
$ app\kens\Debug\kens-part1.exe
$ app\kens\Debug\kens-part2.exe
$ app\kens\Debug\kens-part3.exe
$ app\kens\Debug\kens-part4.exe
$ app\kens\Debug\kens-part1-unreliable.exe
$ app\kens\Debug\kens-part2-unreliable.exe
$ app\kens\Debug\kens-part3-unreliable.exe
$ app\kens\Debug\kens-part4-unreliable.exe
$ app\routing\Debug\routing-all.exe
```

- Running prebuilt solutions
```cmd
$ app\kens\Debug\kens-part1-run-solution.exe
$ app\kens\Debug\kens-part2-run-solution.exe 
$ app\kens\Debug\kens-part3-run-solution.exe
$ app\kens\Debug\kens-part4-run-solution.exe
$ app\kens\Debug\kens-part1-unreliable-run-solution.exe
$ app\kens\Debug\kens-part2-unreliable-run-solution.exe 
$ app\kens\Debug\kens-part3-unreliable-run-solution.exe
$ app\kens\Debug\kens-part4-unreliable-run-solution.exe
```

