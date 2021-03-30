[`TCPAssignment::systemCallback`](https://github.com/ANLAB-KAIST/KENSv3/blob/3c6c7084193a26660c75fff1192afc1c3104b51f/app/kens/TCPAssignment.cpp#L30-L31) method does not have a return value. Therefore, you must use a [`returnSystemCall`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_system_call_interface.html) method. It is because not all system calls are able to return immediately. Accept  system calls, for example, need to be blocked until a new connection setup. Note that you should have to store system call’s UUID to return it later.

Note that returning `systemCallback` without calling `returnSystemCall` will block application.

## Example

```c++
void TCPAssignment::systemCallback(UUID syscallUUID, int pid,
                                   const SystemCallParameter &param) {

    this->returnSystemCall(syscallUUID, -ENOSYS); // returns -ENOSYS (Function not implemented) from system call `syscallUUID`
}
```