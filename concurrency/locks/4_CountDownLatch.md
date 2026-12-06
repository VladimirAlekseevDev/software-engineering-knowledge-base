# CountDownLatch

## Overview

`CountDownLatch(n)` starts with `n` signals remaining. Each `countDown()` lowers the count without waiting. At zero, all waiters can proceed and the latch stays open. Use a fresh latch for each batch.

Use count `1` as a start gate or count `N` to wait for `N` completion signals. The count tracks calls, so a single thread can signal several times. A zero initial count opens the latch immediately. A negative count is invalid. [Java API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html)

## Core API

| Method | Behavior |
| --- | --- |
| `countDown()` | Decrement the count if positive. |
| `await()` | Wait interruptibly until zero. |
| `await(timeout, unit)` | Return `true` at zero or `false` on timeout. Supports interruption. |
| `getCount()` | Read the current count for diagnostics. |

## Example

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

final class LatchExample {
    static int[] collect() throws InterruptedException {
        int[] results = new int[2];
        CountDownLatch done = new CountDownLatch(results.length);
        for (int i = 0; i < results.length; i++) {
            int slot = i;
            new Thread(() -> {
                try {
                    results[slot] = (slot + 1) * (slot + 1);
                } finally {
                    done.countDown();
                }
            }).start();
        }
        if (!done.await(5, TimeUnit.SECONDS)) {
            throw new IllegalStateException("Workers timed out");
        }
        return results; // [1, 4]
    }
}
```

## Memory Visibility

Actions before each count-reducing `countDown()` **happen-before** actions after a successful `await()` on the same latch. Workers can publish writes to separate array slots, as above. Concurrent writes to the same mutable state still need coordination. A timeout, interruption, or extra countdown after zero gives no new publication guarantee. [Memory consistency contract](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html)

## Best Practices

- Define one signal per expected event. For task completion, signal in `finally` and account separately for tasks rejected or cancelled before they start.
- Report failures separately or use `Future` to capture results and exceptions. Use a timed wait when a signal might be missing and propagate interruption when possible.

## Common Pitfalls

- Missing signals stall waiters. Duplicate signals can open the latch early.
- Waiting while holding a lock or occupying all pool workers can prevent signalling work from running. `await()` retains any locks held by the caller.
- Timeout leaves the latch and workers running. Apply any cancellation policy separately.

## Interview Questions

**Does opening the latch mean the tasks succeeded or their threads terminated?** It means the expected signals arrived. Tasks can signal after failure or keep running after signalling.

**When should I use a barrier instead?** Use a latch to wait for signals without making signallers wait. Use a barrier when a fixed group must wait for each other every phase. [CyclicBarrier](5_CyclicBarrier.md)
