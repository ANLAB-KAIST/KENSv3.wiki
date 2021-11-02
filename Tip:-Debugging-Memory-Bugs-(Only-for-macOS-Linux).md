In KENS, which is a C++-based project, [memory bugs](https://en.wikipedia.org/wiki/Memory_corruption) are one of the major sources of failures (segmentation fault, data race, memory corruption, etc.).
However, fixing memory bugs is not an easy task even for experienced programmers.

KENS provides an [address sanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer) option for memory debugging (only for macOS/Linux).

You can try address sanitizer using the below instructions.

```bash
$ mkdir build && cd build
$ cmake -DSANITIZER=address ..
$ make -j
$ ./app/kens/kens-part1
```

If there is a memory bug, address sanitizer prints like below.
You can use this output (stack traces, address) to debug memory bugs. 

```
=================================================================
==31759==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000638 at pc 0x564b9be19d81 bp 0x7ffd48b01970 sp 0x7ffd48b01968
READ of size 4 at 0x602000000638 thread T0
    #0 0x564b9be19d80 in E::TCPAssignment::initialize() /home/pusnow/E/app/kens/TCPAssignment.cpp:28
    #1 0x564b9bdefe20 in E::Host::initializeHostModule(char const*) (/home/pusnow/E/build/app/kens/kens-part1+0x33e20)
    #2 0x564b9be00449 in TestEnv1<E::TCPAssignmentProvider>::SetUp() /home/pusnow/E/app/kens/testenv.hpp:139
    #3 0x564b9bf3e748 in void testing::internal::HandleSehExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2433
    #4 0x564b9bf30363 in void testing::internal::HandleExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2469
    #5 0x564b9bedd971 in testing::Test::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2503
    #6 0x564b9beded86 in testing::TestInfo::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2684
    #7 0x564b9bedfa02 in testing::TestSuite::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2816
    #8 0x564b9befaf08 in testing::internal::UnitTestImpl::RunAllTests() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:5338
    #9 0x564b9bf40fd1 in bool testing::internal::HandleSehExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2433
    #10 0x564b9bf32c2c in bool testing::internal::HandleExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2469
    #11 0x564b9bef7d97 in testing::UnitTest::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:4925
    #12 0x564b9becae7f in RUN_ALL_TESTS() /home/pusnow/E/build/_deps/googletest-src/googletest/include/gtest/gtest.h:2473
    #13 0x564b9becad82 in main /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest_main.cc:45
    #14 0x7f73f848fd09 in __libc_start_main ../csu/libc-start.c:308
    #15 0x564b9bdef499 in _start (/home/pusnow/E/build/app/kens/kens-part1+0x33499)

0x602000000638 is located 4 bytes to the right of 4-byte region [0x602000000630,0x602000000634)
allocated by thread T0 here:
    #0 0x7f73f8a24e8f in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cpp:145
    #1 0x564b9be19d41 in E::TCPAssignment::initialize() /home/pusnow/E/app/kens/TCPAssignment.cpp:26
    #2 0x564b9bdefe20 in E::Host::initializeHostModule(char const*) (/home/pusnow/E/build/app/kens/kens-part1+0x33e20)
    #3 0x564b9be00449 in TestEnv1<E::TCPAssignmentProvider>::SetUp() /home/pusnow/E/app/kens/testenv.hpp:139
    #4 0x564b9bf3e748 in void testing::internal::HandleSehExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2433
    #5 0x564b9bf30363 in void testing::internal::HandleExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2469
    #6 0x564b9bedd971 in testing::Test::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2503
    #7 0x564b9beded86 in testing::TestInfo::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2684
    #8 0x564b9bedfa02 in testing::TestSuite::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2816
    #9 0x564b9befaf08 in testing::internal::UnitTestImpl::RunAllTests() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:5338
    #10 0x564b9bf40fd1 in bool testing::internal::HandleSehExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2433
    #11 0x564b9bf32c2c in bool testing::internal::HandleExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*) /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:2469
    #12 0x564b9bef7d97 in testing::UnitTest::Run() /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest.cc:4925
    #13 0x564b9becae7f in RUN_ALL_TESTS() /home/pusnow/E/build/_deps/googletest-src/googletest/include/gtest/gtest.h:2473
    #14 0x564b9becad82 in main /home/pusnow/E/build/_deps/googletest-src/googletest/src/gtest_main.cc:45
    #15 0x7f73f848fd09 in __libc_start_main ../csu/libc-start.c:308

SUMMARY: AddressSanitizer: heap-buffer-overflow /home/pusnow/E/app/kens/TCPAssignment.cpp:28 in E::TCPAssignment::initialize()
Shadow bytes around the buggy address:
  0x0c047fff8070: fa fa fd fd fa fa fd fd fa fa fd fa fa fa fd fa
  0x0c047fff8080: fa fa fd fd fa fa fd fa fa fa 00 00 fa fa fd fd
  0x0c047fff8090: fa fa fd fd fa fa fd fa fa fa 00 00 fa fa fd fd
  0x0c047fff80a0: fa fa fd fd fa fa fd fd fa fa fd fa fa fa 00 00
  0x0c047fff80b0: fa fa fd fd fa fa 00 00 fa fa 00 00 fa fa 00 00
=>0x0c047fff80c0: fa fa 00 00 fa fa 04[fa]fa fa fa fa fa fa fa fa
  0x0c047fff80d0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff80e0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff80f0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff8100: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff8110: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Partially addressable: 01 02 03 04 05 06 07 
  Heap left redzone:       fa
  Freed heap region:       fd
  Stack left redzone:      f1
  Stack mid redzone:       f2
  Stack right redzone:     f3
  Stack after return:      f5
  Stack use after scope:   f8
  Global redzone:          f9
  Global init order:       f6
  Poisoned by user:        f7
  Container overflow:      fc
  Array cookie:            ac
  Intra object redzone:    bb
  ASan internal:           fe
  Left alloca redzone:     ca
  Right alloca redzone:    cb
  Shadow gap:              cc
==31759==
```


