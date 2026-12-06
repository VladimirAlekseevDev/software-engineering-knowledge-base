# ReentrantLock

## Overview

`ReentrantLock` is an exclusive, thread-owned lock. Reacquiring it increments the owner's hold count. Each successful acquisition needs a matching `unlock()`. The final release allows another thread to acquire. A non-owner calling `unlock()` gets `IllegalMonitorStateException`. [ReentrantLock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)

## Fairness and Conditions

- Default mode is nonfair. `new ReentrantLock(true)` favors the longest-waiting thread under contention. Fairness governs admission and can reduce throughput.
- Untimed `tryLock()` may bypass queued threads. The timed overload honors fairness for non-reentrant acquisition.
- Multiple `Condition` objects can separate waiting predicates. Hold the lock and check each predicate in a loop. [Usage and memory guarantees](1_Overview.md#basic-usage)

## Best Practices

- Acquire immediately before `try` and release in `finally`. Choose timed or interruptible acquisition when waiting needs a limit or cancellation.

## Common Pitfalls

- An unmatched reentrant hold can keep the lock held after a method returns.
- `isLocked()` and queue estimates are diagnostics. Acquire the lock before accessing protected state.

## Interview Questions

**Which performs better, `ReentrantLock` or a `synchronized` block?**

It depends on the JVM, contention, critical-section duration, and fairness policy. Fair `ReentrantLock` can cost throughput compared with nonfair mode. Start with `synchronized` for simple blocks. Choose `ReentrantLock` when timed or interruptible acquisition or multiple conditions are needed. If speed drives the choice, use JMH on the target JDK to compare throughput and latency with representative contention.
