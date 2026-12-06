# Semaphore

## Overview

`Semaphore` controls admission with a count of available permits. With `N` permits and one permit per operation, it caps concurrent operations at `N` when each permit is returned exactly once. Use it for in-flight requests or scarce resources. Per-second quotas need a rate limiter.

The count starts at the constructor value and grows on each release. Permits have no owner, so another thread can release them. Reacquisition consumes another permit, even from the same thread. Start at `1` for binary exclusion or `0` for consumable signals. [Java API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html)

## Core API

| Method | Behavior |
| --- | --- |
| `acquire()` / `acquire(n)` | Wait interruptibly for one permit or for all `n` together. |
| `acquireUninterruptibly()` | Keep waiting when interrupted and preserve interrupt status on return. |
| `tryAcquire()` / `tryAcquire(n)` | Attempt immediately. `true` means the permit or permits were acquired. |
| `tryAcquire(timeout, unit)` | Wait interruptibly and return `false` on timeout. Also supports a permit count. |
| `release()` / `release(n)` | Add permits and allow eligible waiters to proceed. |

## Example

One shared limiter admits up to eight concurrent calls. The timeout applies to admission.

```java
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;

final class RequestLimiter {
    private final Semaphore slots = new Semaphore(8);

    boolean tryRun(Runnable request) throws InterruptedException {
        if (!slots.tryAcquire(100, TimeUnit.MILLISECONDS)) {
            return false;
        }
        try {
            request.run();
            return true;
        } finally {
            slots.release();
        }
    }
}
```

## Fairness and Memory Visibility

- Default nonfair mode allows barging. Fair mode (`new Semaphore(n, true)`) grants permits in FIFO order at an internal acquisition point. A request for three permits can hold up a later single-permit request even when two are free.
- Untimed `tryAcquire()` bypasses fairness. `tryAcquire(0, TimeUnit.SECONDS)` respects the fairness setting and checks for interruption.
- Actions before `release()` **happen-before** actions after a subsequent successful acquisition in another thread. Operations admitted simultaneously still need coordination for shared mutable state. [Java API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html)
- OpenJDK uses AQS for waiting and CAS to update the permit count. [OpenJDK implementation](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/Semaphore.java)

## Best Practices

- Release only after successful acquisition and return exactly the acquired count in `finally`. For async work, hold the permit until the work actually ends.
- Use `acquire(n)` when all permits are needed together. Acquiring them one at a time can deadlock callers holding partial allocations.
- Return an actual pooled resource before releasing its permit. Keep the pool's bookkeeping thread-safe.

## Common Pitfalls

- Extra releases inflate capacity. Missing releases eventually stall callers.
- `availablePermits()` and `getQueueLength()` are diagnostics. Use `tryAcquire()` for an atomic reservation.
- Waiting while holding a lock needed by the releaser can deadlock. Bound waiting separately when the number of queued requests matters.

## Interview Questions

**How does a binary semaphore differ from `ReentrantLock`?** Another thread can release a semaphore permit. A reentrant lock tracks the owner and allows it to reacquire without waiting.

**How does a zero-permit semaphore differ from `CountDownLatch(1)`?** One release adds one consumable permit. One countdown permanently opens the latch for all waiters.
