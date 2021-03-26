In KENS, you have to manage file descriptors in per-process basis. You can use file descriptor management methods in `SystemCallInterface`.
You can create a new file descriptor using [`SystemCallInterface::createFileDescriptor`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_system_call_interface.html).
This method allocates a new file descriptor in a POSIX-compliant way and returns it.
Also, you can remove a specific file descriptor using [`removeFileDescriptor`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_system_call_interface.html).