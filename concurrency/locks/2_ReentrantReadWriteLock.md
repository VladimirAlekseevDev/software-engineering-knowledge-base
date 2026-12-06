# ReentrantReadWriteLock

## Overview

One `ReadWriteLock` supplies two associated `Lock` views. `readLock()` admits concurrent readers. `writeLock()` excludes other threads in either mode. Use it when reads dominate and overlapping read work offsets the extra coordination. Benchmark against a simple mutex for short reads or frequent writes. [ReadWriteLock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html)

## Basic Usage

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

final class Catalog {
    private final ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
    private final Lock read = rw.readLock();
    private final Lock write = rw.writeLock();
    private final Map<String, String> entries = new HashMap<>();

    Map<String, String> snapshot() {
        read.lock();
        try {
            return Map.copyOf(entries);
        } finally {
            read.unlock();
        }
    }

    void put(String key, String value) {
        write.lock();
        try {
            entries.put(key, value);
        } finally {
            write.unlock();
        }
    }
}
```

The example assumes non-null keys and values. The copy stays usable after release because its structure is detached and the values are immutable.

## Visibility and Ownership

- A write release publishes prior changes to subsequent read and write acquisitions. Fields accessed consistently through this pair need no additional `volatile`.
- Readers can reacquire read. The writer can reacquire write or acquire read. Each acquisition adds a hold owned by the current thread.
- Releasing a hold the current thread lacks throws `IllegalMonitorStateException`. A writer remains exclusive until its last write hold is released.

## Changing Lock Mode

| Transition | Pattern |
| --- | --- |
| Read → write | Release all read holds, acquire write, then recheck the condition. Another thread may change the state in the gap. Holding read while blocking for write can stall indefinitely. |
| Write → read | Acquire read while holding write, then release all write holds. Keep read until the remaining read-only work finishes. Other writers cannot intervene in the transition. |

## Fairness and Conditions

- `new ReentrantReadWriteLock()` uses nonfair admission, which can indefinitely delay a waiter. Fair mode uses approximate arrival order and can admit a group of readers together.
- Both lock views support timed and interruptible acquisition. Untimed `tryLock()` can bypass queued threads. Timed acquisition respects the fairness policy, subject to reentrancy.
- Only the write view supports `newCondition()`. Waiting releases write holds and restores them on reacquisition. Avoid retaining read holds while waiting because they can block the writer that would make the predicate true. [Class contract](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html) · [WriteLock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.WriteLock.html)

## Best Practices

- Use the same lock pair for each invariant. Keep writes and expensive reads short.
- Return immutable values or detached copies when callers will use results outside the lock.

## Common Pitfalls

- A getter that mutates state, such as access-order `LinkedHashMap.get()`, requires the write lock.
- Queue estimates and lock counts are for diagnostics. Use acquisition to obtain protected access.

## Interview Questions

**Can a lock be upgraded atomically?** Read-to-write upgrade is unsupported. Release, reacquire, and recheck.

**Why acquire read before releasing write during downgrade?** The read hold closes the gap in which another writer could otherwise modify the state.
