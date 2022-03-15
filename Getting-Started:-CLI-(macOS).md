## Prerequisites

### Install Command Line Tools or Xcode

- Command Line Tools: `xcode-select --install`
- [Xcode](https://itunes.apple.com/us/app/xcode/id497799835)

### Install CMake

- [via CMake Homepage](https://cmake.org/download/)
- via Homebrew: `brew install cmake`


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

### Socket Programming (PA#1)

Run following binary.

```bash
$ ./app/echo/echo
```

You can use non-kens binary to run the echo application via following.

```bash
$ ./app/echo/echo-non-kens
```


### TCP (PA#2 & PA#3)

Run following binaries to test your TCP implementation (part1 and part2 for PA#2).

#### Part 1 & 2 (PA#2)

```bash
$ ./app/kens/kens-part1
$ ./app/kens/kens-part2
```

#### Part 3 and unreliable tests (PA#3)


```bash
$ ./app/kens/kens-part3
$ ./app/kens/kens-part1-unreliable
$ ./app/kens/kens-part2-unreliable
$ ./app/kens/kens-part3-unreliable
```

#### Running prebuilt solutions

You can run KENS with prebuilt solutions.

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



### Routing (PA#4)

Use routing-all to test routing assignment.

```bash
$ ./app/routing/routing-all
```


