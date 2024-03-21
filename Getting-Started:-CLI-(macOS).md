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

Using random seed.

```bash
$ RANDOM_SEED=1234 ./app/echo/echo
```

You can use non-kens binary to run the echo application via following.

```bash
$ ./app/echo/echo-non-kens
```


### TCP

Run following binaries to test your TCP implementation (part1 and part2 for PA#2).

#### Open, bind, handshake, and close (PA#2)

```bash
$ ./app/kens/test-kens-open
$ ./app/kens/test-kens-bind
$ ./app/kens/test-kens-handshake
$ ./app/kens/test-kens-close
```

Using random seed.

```bash
$ RANDOM_SEED=1234 ./app/kens/test-kens-open
$ RANDOM_SEED=1234 ./app/kens/test-kens-bind
$ RANDOM_SEED=1234 ./app/kens/test-kens-handshake
$ RANDOM_SEED=1234 ./app/kens/test-kens-close
```

#### Transfer and unreliable tests (PA#3)


```bash
$ ./app/kens/test-kens-transfer
$ ./app/kens/test-kens-open-unreliable
$ ./app/kens/test-kens-bind-unreliable
$ ./app/kens/test-kens-handshake-unreliable
$ ./app/kens/test-kens-close-unreliable
$ ./app/kens/test-kens-transfer-unreliable
```

Using random seed.

```bash
$ RANDOM_SEED=1234 ./app/kens/test-kens-transfer
$ RANDOM_SEED=1234 ./app/kens/test-kens-open-unreliable
$ RANDOM_SEED=1234 ./app/kens/test-kens-bind-unreliable
$ RANDOM_SEED=1234 ./app/kens/test-kens-handshake-unreliable
$ RANDOM_SEED=1234 ./app/kens/test-kens-close-unreliable
$ RANDOM_SEED=1234 ./app/kens/test-kens-transfer-unreliable
```

#### Running prebuilt solutions

You can run KENS with prebuilt solutions.

- Running prebuilt solutions
```bash
$ ./app/kens/test-kens-open-run-solution
$ ./app/kens/test-kens-bind-run-solution
$ ./app/kens/test-kens-handshake-run-solution
$ ./app/kens/test-kens-close-run-solution
$ ./app/kens/test-kens-transfer-run-solution
$ ./app/kens/test-kens-open-unreliable-run-solution
$ ./app/kens/test-kens-bind-unreliable-run-solution
$ ./app/kens/test-kens-handshake-unreliable-run-solution
$ ./app/kens/test-kens-close-unreliable-run-solution
$ ./app/kens/test-kens-transfer-unreliable-run-solution
```


### Routing (PA#4)

Use routing-all to test routing assignment.

```bash
$ ./app/routing/routing-all
```


