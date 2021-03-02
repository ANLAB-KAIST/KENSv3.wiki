See `E_Host.hpp`

```c++
  /**
   * @brief When a system call is invoked by an application,
   * this callback function is automatically called.
   * To handle system call events, override this function.
   *
   * @note IMPORTANT: Every system call automatically blocks the
   * caller application. Every system call should be unblocked manually.
   * For simple non-blocking functions, just call the unblocking utility
   * at the end of the handler.
   *
   * @param syscallUUID Unique ID for this system call request.
   * @param pid Process who raised this system call request.
   * @param param Parameters given this system call.
   *
   * @see returnSystemCall
   */
  virtual void systemCallback(UUID syscallUUID, int pid,
                              const SystemCallParameter &param) = 0;

  /**
   * @brief Unblocks a blocked system call with return value.
   *
   * @param syscallUUID Unique ID for the system call to be unblocked.
   * @param val return value of the system call.
   * @note You cannot override this function.
   *
   * @see returnSystemCall
   */
  virtual void returnSystemCall(UUID syscallUUID, int val) final;

  /**
   * @brief Create a file descriptor for a certain process.
   * The created file descriptor is automatically bound to
   * the domain and protocol of this module.
   * Proper system call request using this file descriptor
   * will be passed to the SystemCallInterface
   * which created the file descriptor.
   *
   * @param processID Create a file descriptor for this process.
   * @return Created file descriptor.
   * @note You cannot override this function.
   */
  virtual int createFileDescriptor(int processID) final;

  /**
   * @brief Close a file descriptor.
   * Closed file descriptor becomes invalid
   * and loses connection between this SystemCallInterface.
   * Any system call request on invalid file descriptor will fail.
   *
   * @param processID PID of the file descriptor owner.
   * @param fd File descriptor to be closed.
   * @note You cannot override this function.
   */
  virtual void removeFileDescriptor(int processID, int fd) final;
```

