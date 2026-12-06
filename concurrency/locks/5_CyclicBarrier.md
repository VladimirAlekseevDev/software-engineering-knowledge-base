# CyclicBarrier

## Overview

`CyclicBarrier` lets a fixed number of participants wait for each other at the end of a phase. The last arrival trips the barrier and runs its optional action on the same thread before participants proceed. Every successful phase starts a new generation automatically. Use it for iterative parallel work with a fixed group. `Phaser` supports changing participation. [Java API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html)

## Core API

| Method | Behavior |
| --- | --- |
| `new CyclicBarrier(parties, action)` | Require exactly `parties` arrivals per generation. `parties` must be positive. The action is optional. |
| `await()` | Arrive and wait interruptibly. Return an arrival index, from `parties - 1` for the first arrival to `0` for the last. |
| `await(timeout, unit)` | Limit the wait for other arrivals. Throws `TimeoutException` on expiry. |
| `isBroken()` / `getNumberWaiting()` | Inspect the generation's status or waiter count. |
| `reset()` | Break any existing waiters out and start a fresh generation. |

## Example

Both workers complete each phase before the action sums their results. Partial results are reused only after the action returns.

```java
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

final class BarrierExample {
    static void runPhases() throws Exception {
        int[] partial = new int[2];
        CyclicBarrier barrier = new CyclicBarrier(2,
                () -> System.out.println(partial[0] + partial[1]));

        try (var pool = Executors.newFixedThreadPool(2)) {
            var first = pool.submit(() -> {
                work(0, partial, barrier);
                return null;
            });
            var second = pool.submit(() -> {
                work(1, partial, barrier);
                return null;
            });
            first.get();
            second.get();
        }
    }

    private static void work(int slot, int[] partial, CyclicBarrier barrier)
            throws Exception {
        for (int phase = 1; phase <= 2; phase++) {
            partial[slot] = (slot + 1) * phase;
            barrier.await(5, TimeUnit.SECONDS);
        }
    }
}
```

The example uses Java 19+ executor cleanup and prints `3` followed by `6`.

## Memory Visibility and Failure

- Phase writes before `await()` **happen-before** the barrier action. The action's writes happen-before peers continue after successful `await()`.
- A timeout or interruption while waiting breaks the generation. The affected participant gets `TimeoutException` or `InterruptedException`. Peers normally get `BrokenBarrierException`, as do new arrivals before recovery.
- If the action throws, the last arrival receives that failure and peers leave exceptionally.
- Failure before arrival leaves peers waiting unless they have a timeout or a cancellation policy. Barrier timeouts do not bound the action's runtime.
- A broken group must coordinate before resetting or moving to a fresh barrier. [Java API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html)

## Best Practices

- Give the executor enough workers for every participant to reach the barrier. Keep the action short and independent of waiting peers.
- Use a separate buffer or another barrier when all readers must finish before writers reuse phase data.

## Common Pitfalls

- Resetting after a successful phase can break waiters that already reached the next one.
- `await() == 0` elects the last arrival after peers are free to proceed. Put work that must finish first in the barrier action.
- Waiting retains locks already held. Release any lock needed by a participant before waiting.

## Interview Questions

**How does it differ from a latch?** The barrier counts arrivals that also wait, and it reuses the same participant count each phase. A latch opens permanently once it receives all its independent signals. [CountDownLatch](4_CountDownLatch.md)

**Does a barrier make writes within one phase thread-safe?** It orders work across the phase boundary. Conflicting writes before the boundary still need coordination.
