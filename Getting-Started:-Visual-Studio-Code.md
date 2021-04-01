## Prerequisites

### Install CLI prerequisites
- for [Windows](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Windows))
- for [Windows + WSL](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Windows-WSL))
- for [macOS](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(macOS)#prerequisites)
- for [Linux](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Linux)#prerequisites) 


### Install Visual Studio Code

- [Download Visual Studio Code](https://code.visualstudio.com)

### Install Visual Studio Code plugins

- [Installing Visual Studio Code plugins](https://code.visualstudio.com/docs/editor/extension-gallery)
- [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
- [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
- [Remote - WSL (only for Windows + WSL)](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl)

## Build and run

1. Download and extract [latest version](https://github.com/ANLAB-KAIST/KENSv3/archive/master.zip).
2. Launch Visual Studio Code and open the extracted directory. For Widnows + WSL, please follow this [instructions](https://docs.microsoft.com/windows/wsl/tutorials/wsl-vscode).
3. Go to CMake menu
![vscode-1](http://anlab-kaist.github.io/KENSv3/img/vscode-1.png)
4. Configure CMake project

> **Note**
>
> You may have to select a kit for CMake. Try [Unspecified] first, and specify a compiler if there is an error.

![vscode-2](http://anlab-kaist.github.io/KENSv3/img/vscode-2.png)
![vscode-3](http://anlab-kaist.github.io/KENSv3/img/vscode-3.png)
5. Select and right click target to build
6. Build or run selected target

![vscode-5](http://anlab-kaist.github.io/KENSv3/img/vscode-5.png)
![vscode-6](http://anlab-kaist.github.io/KENSv3/img/vscode-6.png)



## Troubleshooting

### CMake Tools Error

Try "Reset CMake Tools extension state" section in [VSCode CMake Tools Troubleshoot](https://github.com/microsoft/vscode-cmake-tools/blob/develop/docs/troubleshoot.md).

### Intellisense C++17 Configuration

Set `cppStandard` to `c++17` in `c_cpp_properties.json` file. See [Visual Studio Code C/C++ configurations](https://code.visualstudio.com/docs/cpp/config-msvc#_cc-configurations).
