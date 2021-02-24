## Prerequisites

- Install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10). WSL 2 is not tested. We recommend Debian 10 or Ubuntu 20.04.
- Install development tools in WSL.
```bash
sudo apt update && sudo apt install -y g++ gdb make ninja-build rsync zip
```
- Install [Visual Studio 2019](https://visualstudio.microsoft.com/vs/). Other versions are not tested.
- Install "Desktop development with C++" and "Linux development with C++" (including "C++ CMake tools for Linux") workloads using Visual Studio Installer. 


## Project setup

1. Download and extract [latest version](https://github.com/ANLAB-KAIST/KENSv3/archive/master.zip).
2. Open extracted folder via "Open a local folder"
![vs-1](http://anlab-kaist.github.io/KENSv3/img/vs-1.png)
3. "Manage Configurations..."

![vs-2](http://anlab-kaist.github.io/KENSv3/img/vs-2.png)

4. Remove "x64-Debug" and add "WSL-GCC-Debug"

![vs-3](http://anlab-kaist.github.io/KENSv3/img/vs-3.png)

5. Save file

6. Select yes to automatically download and install CMake
![vs-4](http://anlab-kaist.github.io/KENSv3/img/vs-4.png)

7. Project setup complete
![vs-5](http://anlab-kaist.github.io/KENSv3/img/vs-5.png)

## Build and run

1. Select target to run

![vs-6](http://anlab-kaist.github.io/KENSv3/img/vs-6.png)

2. Build and run selected target. (Open Linux Console Window via Debug > Linux Console)
![vs-10](http://anlab-kaist.github.io/KENSv3/img/vs-10.png)

## Debugging

1. Navigate to `TCPAssignment.cpp` and add a breakpoint
![vs-8](http://anlab-kaist.github.io/KENSv3/img/vs-8.png)
2. Build and run to run debugger
![vs-9](http://anlab-kaist.github.io/KENSv3/img/vs-9.png)



