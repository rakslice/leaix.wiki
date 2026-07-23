The case where `hdintr: null pointer` happens is the case where the `hdtab.ib_active` flag is set, but where the actual queue of `buf`s being processed is empty. The flag being set suggests there is an operation in progress, in which case there must have been something in the queue that was waiting for it to complete. This is a reasonable consistency condition to expect.

`hdstrategy()` is the common point in the driver where it gets called to process an I/O operation recorded in a `buf`, whether it's its own `buf` from e.g. `hdread()` and `hdwrite()` or from the OS because of e.g. filesystem activity.

The logic of it is fairly straightforward. It calls `hdenqueue()` to check the `buf` to see if it's a valid operation to do, and if it is, to put it in the queue. Then if it queued the `buf`, if `ib_active` isn't set (in other words, its state machine is not already running, with a suspended function in progress or pending operation in flight waiting for an interrupt), it sets the initial state and sets `ib_active`, and then directly runs the interrupt handler `hdintr()`.

The main logic of the state machine is in `hdintr()`. The implementation is `do {} while (true);` loop, where in the individual state cases if they just `break`, they keep going within this current instance of the interrupt handler run.

As it concerns the queue and the `ib_active` flag, eventually when an individual back-end I/O operation has finished we get to state 7, which checks whether this individual back-end operation is finishing off the entire requested multi-block command. If it is, the queue is advanced to its next `buf`, linked-list wise. If the queue is now empty, then the state machine is shutting down, and we set the next state 8. The last thing before completing state 7 is the `iodone()` call, so if it's possible for it to suspend, the queue is already and empty and state 8 is already set. After that it `break`s.

In state 8, it just clears `ib_active` and then `return`s.

All of that is solid in terms of code path; there is no way it could miss clearing `ib_active` when the queue has been emptied, due to some kind of basic control code fault. This must be some kind of race condition.

Concurrency wise, all the critical sections here are provided with interrupt priority levels, provided by the `spl*()` family of functions and the interrupt handler itself.