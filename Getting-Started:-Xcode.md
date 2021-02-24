## Prerequisites

### Install Xcode

- [Xcode](https://itunes.apple.com/us/app/xcode/id497799835)

### Install CMake

- [via CMake Homepage](https://cmake.org/download/)
- via Homebrew: `brew install cmake`


## Prepare Project

1. Download and extract [latest version](https://github.com/ANLAB-KAIST/KENSv3/archive/master.zip).
2. Open terminal and go to the extracted directory
3. Prepare project files
```bash
$ cmake -B build -GXcode .
```
4. Move to build directory
```bash
$ cd build
```
5. Open Xcode project
```
$ open e.xcodeproj 
```

## Build and Test

1. Select target to test
![xcode-1](http://anlab-kaist.github.io/KENSv3/img/xcode-1.png)
![xcode-2](http://anlab-kaist.github.io/KENSv3/img/xcode-2.png)

2. Build and run
![xcode-3](http://anlab-kaist.github.io/KENSv3/img/xcode-3.png)


## Debug


1. Go to `TCPAssignment.cpp` 
![xcode-4](http://anlab-kaist.github.io/KENSv3/img/xcode-4.png)
2. Add a break point
![xcode-5](http://anlab-kaist.github.io/KENSv3/img/xcode-5.png)
3. Build and run
![xcode-6](http://anlab-kaist.github.io/KENSv3/img/xcode-6.png)



