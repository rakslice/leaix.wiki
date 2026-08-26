([Moved.](https://codeberg.org/rakslice/leaix/wiki/investigation-of-hdintr%3A-null-pointer) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

## The basics of the fault

Sometimes, while doing I/O normally with the stock AIX PS/2 IDE driver, and in the absence of any other problem, the system outputs `hdintr: null pointer` to the console and stops dead, requiring a manual forced reset.

Looking into the code of the `hd` driver, this case where the `hdintr: null pointer` error happens is the case where the `hdtab.ib_active` flag is set, which indicates that the driver's back-end is already running and it doesn't need to be started again if another operation is enqueued, but where the actual queue of `struct buf`s corresponding to the I/O operations being processed is completely empty. The flag being set suggests there is an operation in progress, in which case there must have been some I/O operation in the queue that was waiting for it to complete. This is a reasonable consistency condition to expect.

## The basic control flow

`hdstrategy()` is the common point in the driver that gets called to process an I/O operation recorded in a `buf`, whether it's the driver's own `buf` from e.g. `hdread()` and `hdwrite()` or from the OS `buf` pool because of e.g. filesystem activity.

The logic of it is fairly straightforward. It calls `hdenqueue()` to check the `buf` to see if it's a valid operation to do, and if it is, to put it in the queue. Then if it queued the `buf`, if `ib_active` isn't set (in other words, its state machine is not already running, with a function in progress presently suspended for an interrupt, or a pending operation in flight that will end with such an interrupt), it sets the initial state and sets `ib_active`, and then directly runs the interrupt handler `hdintr()`.

The main logic of the state machine is in `hdintr()`. The implementation is in a `do {} while (true);` loop, where in the individual state `switch` `case`s, if they just `break`, execution keeps going within this current instance of the interrupt handler run to process the next state. Only `return`s leave the loop.

As it concerns the queue and the `ib_active` flag, eventually when an individual back-end disk I/O operation has finished we get to state 7, which checks whether this individual disk operation is finishing off the entire requested potentially-multi-block command from the `buf`. If it is, the queue is advanced to its next `buf`, linked-list wise. If the queue is now empty, then the state machine is shutting down, and we set the next state 8. The last thing before completing state 7 is the `iodone()` call, so if it's possible for it to suspend, the queue is already empty and state 8 is already set. After that it `break`s.

In state 8, it just clears `ib_active` and then `return`s.

All of that is solid in terms of code path; as far as I can tell, there is no way it could miss clearing `ib_active` when the queue has been emptied, due to some kind of basic control code bug. This must be some kind of race condition.

## The general concurrency situation

Concurrency wise, all the critical sections used by driver code here are implemented with interrupt priority levels, accessed with the `spl*()` family of functions and the interrupt handler registration itself.  This is a non-multiprocessor system, with only preemption by other processes to worry about. For kernel code, setting a sufficiently high priority level is guaranteed to ensure continued execution.

Each critical section with explicit `spl*()` calls starts by going to the specified priority level while saving the previous priority level, and then at the end restores the priority level to the previous one with `splx()`.

```
int saved_priority;
saved_priority = splfoo();

/* ... critical section code ... */

splx(saved_priority);
```

At the time the interrupt handler is registered, the desired priority level is specified; interrupts are masked from being handled if the current priority level is too high. When the priority level is sufficiently low after an interrupt happens the interrupt is called, with the priority level set to its desired priority level, and the previous priority is restored when it returns.

In unixes where `iodone()` or equivalent can potentially do a `wakeup()`, if `wakeup()` suspends the kernel code and wakes up a process, it saves the current interrupt priority first, and restores it later before the kernel code is resumed.

## The race condition

There are three relevant critical sections here:
- If `hdenqueue()` decides to enqueue, the enqueue (via `disksort()`) is done within a `splblkio()` section.
- If `hdstrategy()` finds that the return value from `hdenqueue()` indicates it enqueued something, it then has an `splblkio()` section where it starts the state machine and directly calls `hdintr()` within, as previously noted.
- When `hdintr()` is registered with `intrattach()`, the requested priority level is `SPL_BLKIO`. When `hdintr()` is run not by being called directly but by being run as an interrupt handler, it is running in a critical section at `splblkio`.

You can probably already see where this is going.

One way or another everything within one `hdintr()` run, such as the emptying of the queue and the clearing of the flag, is within the same critical section; the problem is the blue sky between the two critical sections where the `buf` is queued and where the `active` flag is set. If the state machine was already active when the `buf` was queued, it could have an interrupt just after the critical section where the `buf` was queued, but before the `strategy` can get in to the critical section where the flag is set, and just hog it for whatever reason until that `buf` operation is complete such that the queue is empty before it exits with the state machine now stopped. Then `strategy`'s critical section starts and sees the state machine is stopped and sets `active`, and now the queue is empty but `active` is set.


## Possible Fixes

1. Trivially, to work around the hard stop symptom, the `hdintr: null pointer` case could just read the IDE status port to clear the interrupt and set `ib_active` to `0` again. What would be wrong with that? It's not clear what this stop is intended to protect against.

2. We could put the whole `hdstrategy()` part with the `hdenqueue()` and the flag setting and `hdintr()` call into one big critical section.  This would solve the problem of the space between two separate critical sections.  It would have a performance impact of having interrupts turned off for a longer stretch; I'm not sure to what degree or what the impact would be, but i would expect it to be minor if not trivial.

3. Inside the critical section in `hdstrategy()` for the case where something was enqueued, change the condition so that it checks that `ib_active` is `0` *and* that the queue still has something in it before proceeding.

## And to top it all off

And now we're through that, `hdstrategy()` *isn't* the only point for handling `buf`s, there is also a multi-`buf` version, `hdmbstrategy()`.
The same solutions apply, with the added note for when you're patching `hdmbstrategy()`, that there are multiple `return` statements creating multiple ways out of the function, so when you're making one big critical section it will probably need an `splx()` in every return path.