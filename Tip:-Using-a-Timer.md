When implementing timeouts (e.g. retransmission time out), you have to use timers.
In KENS, there is [`TimerModule` class](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_timer_module.html) for the purpose.
Use the `addTimer` method to set a new timer and cancel it via the `cancelTimer` method.
After the `timeAfter` duration (**nanoseconds**), which is a parameter of `addTimer`, the [`timerCallback`](https://github.com/ANLAB-KAIST/KENSv3/blob/31f4b9b3a50bce20eb06ec435956882e0e1933d8/app/kens/TCPAssignment.cpp#L93-L96) method in `TCPAssignment.cpp` is called.

Note that `payload`'s type is `std::any`. Check [`std::any`](https://en.cppreference.com/w/cpp/utility/any) to learn how to use `std::any` class.