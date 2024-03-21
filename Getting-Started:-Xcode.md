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

## Build and Test (see CLI document for target explanation)

1. Select target to test
![xcode-1](images/xcode-1.png)
![xcode-2](images/xcode-2.png)

2. Build and run


> [!NOTE]  
> - To change random seed, please follow CLI instruction: [[Getting Started: CLI (macOS)]]

![xcode-3](images/xcode-3.png)


## Debug


1. Go to `TCPAssignment.cpp` 
![xcode-4](images/xcode-4.png)
2. Add a break point
![xcode-5](images/xcode-5.png)
3. Build and run
![xcode-6](images/xcode-6.png)



