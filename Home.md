Welcome to the KENSv3 wiki!

## System Requirements

### Operating Systems and Distros

- Recommended: Ubuntu 18.04, Ubuntu 20.04
- Okay: Other Linux distros, macOS, Windows + WSL2
- ~~May Work: Windows Native (MSVC)~~

### Compiler

KENS v3.1 or higher requires [C++17](https://en.cppreference.com/w/cpp/17).

| Environment | Supported Compilers                                         |
| ----------- |------------------------------------------------------------ |
| Windows     | ~~MSVC (19.10), Clang (only 11)~~                            |
| macOS       | AppleClang (10.0.0 or higher)                               |
| Linux       | GCC (7, 8, 9, 10), ~~Clang (7, 8, 9, 10, 11)~~                  |

## Getting Started

|                       |  Supported Environments        |
| --------------------- | ------------------------------ |
| ~~Windows (x64, **obsolete**)~~   | ~~[CLI (obsolete)](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Windows)) , [Visual Studio (obsolete)](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio), [Visual Studio Code (obsolete)](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio-Code)~~         |
| Windows + WSL (x64)   | [CLI](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Windows-WSL)) , [Visual Studio](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio-(WSL)), [Visual Studio Code](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio-Code)     |
| macOS (x64, aarch64)  | [CLI](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(macOS)), [Xcode](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Xcode), [Visual Studio Code](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio-Code)             |
| Linux (x64)           | [CLI](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-CLI-(Linux)), [Visual Studio Code](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Visual-Studio-Code), [IDE (unofficial)](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#extra-generators)  |
| Docker (x64)          | [CLI](https://github.com/ANLAB-KAIST/KENSv3/wiki/Getting-Started:-Docker)                        |

## Project Assignments

| Semester | Documents (PDF) |
| -------- | --------------- |
| 2022 Spring | [PA1](pdfs/2022s/pa1.pdf), TBU |
| 2021 Fall | [PA2](pdfs/2021f/pa2.pdf), [PA2](pdfs/2021f/pa3.pdf), [PA3](pdfs/2021f/pa4.pdf) |
| 2021 Spring | [PA2](pdfs/2021s/pa2.pdf), [PA2](pdfs/2021s/pa3.pdf), [PA3](pdfs/2021s/pa4.pdf) |

## PA and Test Cases

### 2022 Spring

| Project Assignment | Test Binaries |
| ------------------ | ------------- |
| PA1 | `echo` |
| PA2 | `test-kens-bind`, `test-kens-close`, `test-kens-handshake`, `test-kens-open` |
| PA3 | `test-transfer`, `test-kens-bind-unreliable`, `test-kens-close-unreliable`, `test-kens-handshake-unreliable`, `test-kens-open-unreliable`, `test-transfer-unreliable`|
| PA4 | `routing-all` |

## Tips

- [Managing File Descriptors](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Managing-File-Descriptors)
- [Returning a System Call](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Returning-a-System-Call)
- [Sending and Receiving a Packet](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Sending-and-Receiving-a-Packet)
- [Figuring out the Source IP Address to Use](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Figuring-out-the-source-IP-address-to-use)
- [Using a Timer](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Using-a-Timer)
- [Networking Utilities](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Networking-Utilities)
- [Using pcap files](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Using-pcap-files)
- [Debugging Memory Bugs (Only for macOS Linux)](https://github.com/ANLAB-KAIST/KENSv3/wiki/Tip:-Debugging-Memory-Bugs-(Only-for-macOS-and-Linux))

## Resources

- [API Documentation](http://anlab-kaist.github.io/KENSv3/doc/)
- [Statistics](https://github.com/ANLAB-KAIST/KENSv3/wiki/Misc:-Statistics)
- [KENSv2 Paper](https://dl.acm.org/doi/10.1145/2676723.2677304)
- [External Resources](https://github.com/ANLAB-KAIST/KENSv3/wiki/Misc:-External-Resources)
