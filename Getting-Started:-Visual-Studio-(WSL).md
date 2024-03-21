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
![vs-1](images/vs-1.png)
3. "Manage Configurations..."

![vs-2](images/vs-2.png)

4. Remove "x64-Debug" and add "WSL-GCC-Debug"

![vs-3](images/vs-3.png)

5. Save file

6. Select yes to automatically download and install CMake
![vs-4](images/vs-4.png)

7. Project setup complete
![vs-5](images/vs-5.png)

## Build and run (see CLI document for target explanation)

> [!NOTE]  
> - To change random seed, please follow CLI instruction: [[Getting Started: CLI (Linux)]]


1. Select target to run

![vs-6](images/vs-6.png)

2. Build and run selected target. (Open Linux Console Window via Debug > Linux Console)
![vs-10](images/vs-10.png)

## Debugging

1. Go to `TCPAssignment.cpp` and add a breakpoint
![vs-8](images/vs-8.png)
2. Build and run to run debugger
![vs-9](images/vs-9.png)



