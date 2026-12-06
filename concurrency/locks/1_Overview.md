# Locks in Java

## Overview

An exclusive lock protects shared state by letting one thread at a time execute a critical section. Use the same lock for all reads and writes involved in an invariant, such as a check followed by an update.

`synchronized` acquires an object's monitor and releases it automatically when the block exits. `java.util.concurrent.locks.Lock` gives explicit control over acquisition, including immediate attempts, timeouts, and interruptible waits. Reentrancy, fairness, and condition support depend on the implementation. [Lock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)

## Main Lock Implementations and Related Synchronizers

| Type | Implements `Lock`? | Use |
| --- | --- | --- |
| [ReentrantLock](3_ReentrantLock.md) | Yes | Exclusive access with reentrancy, optional fairness, and conditions |
| [ReentrantReadWriteLock](2_ReentrantReadWriteLock.md) | Its `ReadLock` and `WriteLock` views do. The parent implements `ReadWriteLock`. | Concurrent readers and exclusive writers |
| `StampedLock` | Via adapter views | Read/write locking and optimistic reads validated with a stamp. Non-reentrant. |
| [Semaphore](6_Semaphore.md) | No | Limit concurrent access with permits |
| [CountDownLatch](4_CountDownLatch.md) | No | Wait until a one-time count reaches zero |
| [CyclicBarrier](5_CyclicBarrier.md) | No | Make participants wait for each other across repeated phases |

## Core API

| Method | Behavior |
| --- | --- |
| `lock()` | Acquire, waiting if needed. |
| `lockInterruptibly()` | Acquire or throw `InterruptedException`. Check the implementation's support for interrupting a wait. |
| `tryLock()` | Try immediately. A `true` result means the lock was acquired. |
| `tryLock(timeout, unit)` | Wait up to the given duration. Returns `false` on timeout and supports interruption. |
| `unlock()` | Release an acquisition according to the implementation's ownership rules. |
| `newCondition()` | Create a condition tied to the lock when supported. |

## Basic Usage

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

final class LockedCounter {
    private final Lock lock = new ReentrantLock();
    private int value;

    int incrementAndGet() {
        lock.lock();
        try {
            return ++value;
        } finally {
            lock.unlock();
        }
    }
}
```

For a timed or interruptible attempt, enter the `try` block only after acquisition succeeds. Acquisition timeouts do not limit how long the critical section runs.

## Java Memory Model

- Releasing a lock **happens-before** a subsequent successful acquisition of the same lock by another thread. Earlier writes, including those to ordinary fields, become visible to code after acquisition.
- Failed operations and reentrant operations require no additional memory synchronization effects. With an exclusive reentrant lock, another thread can acquire only after the final hold is released.
- Memory ordering governs what reads may observe. Fairness governs who acquires next.
- For an associated read/write pair, releasing the write lock also publishes changes to subsequent read acquisitions. [Lock memory contract](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html#memory-synchronization) · [ReadWriteLock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html)

## Conditions

Hold the associated lock while checking the predicate, waiting, or signalling. `await()` releases that lock while waiting and reacquires it before returning. Use `while (!predicate) condition.await()` because wakeups can be spurious and state can change before reacquisition. Update state before calling `signal()` or `signalAll()`. The signaller still holds the lock until it releases it. [Condition API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)

## Best Practices

- Keep the lock private and stable. Document which state it guards and safely publish the containing object.
- Release in `finally` and keep the critical section short. Acquire multiple locks in a consistent order.
- Prefer `synchronized` for simple lexical locking. Use explicit acquisition when the algorithm needs its features.

## Common Pitfalls

- `synchronized(lock)` and `lock.lock()` acquire independent locks.
- Releasing the lock after an exception leaves any changes already made in place. Preserve or repair the invariant.
- Visibility and mutual exclusion can coexist with deadlock or starvation.

## Interview Questions

**Does `volatile` make `value++` atomic?** No. An exclusive lock can protect the whole read-modify-write sequence.

**Does `tryLock()` just check availability?** No. Success acquires a hold that the caller must release.
