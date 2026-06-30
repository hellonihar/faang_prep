# Mutexes and Locks

Synchronization primitives that prevent race conditions by controlling concurrent access to shared resources.

## Types

| Type              | Description                                          | Fairness        |
| ----------------- | ---------------------------------------------------- | --------------- |
| Mutex             | Exclusive access (one thread at a time)              | Varies          |
| Semaphore         | Counter-based access (N threads at a time)           | Varies          |
| Read-Write Lock   | Shared reads, exclusive writes                       | Usually write-prefer |
| Spinlock          | Busy-waits instead of blocking                       | Depends on impl |
| Reentrant Lock    | Same thread can acquire lock multiple times          | Configurable    |
| Condition Variable | Block until a condition is signaled                 | N/A             |

## Example

```java
// ReentrantLock
class Counter {
    private int count = 0;
    private final Lock lock = new ReentrantLock();

    void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock(); // always unlock in finally
        }
    }

    // Try-lock with timeout
    boolean tryIncrement(long timeout, TimeUnit unit) throws InterruptedException {
        if (lock.tryLock(timeout, unit)) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false;
    }
}

// ReadWriteLock — many readers, exclusive writer
class Cache {
    private Map<String, String> map = new HashMap<>();
    private final ReadWriteLock rw = new ReentrantReadWriteLock();

    String get(String key) {
        rw.readLock().lock();
        try {
            return map.get(key);
        } finally {
            rw.readLock().unlock();
        }
    }

    void put(String key, String val) {
        rw.writeLock().lock();
        try {
            map.put(key, val);
        } finally {
            rw.writeLock().unlock();
        }
    }
}

// Synchronized block (intrinsic lock)
class SafeList {
    private final List<String> list = new ArrayList<>();

    void add(String item) {
        synchronized (this) {
            list.add(item);
        }
    }
}
```

## Performance Comparison

| Primitive        | Contention Cost | Memory Overhead | Best For                        |
| ---------------- | --------------- | --------------- | ------------------------------- |
| `synchronized`   | Medium          | Low             | Simple critical sections        |
| `ReentrantLock`  | Low (configurable) | Medium       | Timeouts, interrupts, fairness  |
| `ReadWriteLock`  | Low for reads   | Medium          | Read-heavy workloads            |
| `Semaphore`      | Low             | Low             | Pooling, throttling             |
| `Spinlock`       | High (busy-wait)| None            | Very short waits, no context switch overhead |

## Best Practices

- Hold locks for the **shortest possible time** — minimize the critical section
- Always unlock in a `try`/`finally` block (or use try-with-resources for `AutoCloseable` locks)
- Use `synchronized` for simple cases; use `Lock` for advanced features (timeout, try-lock, fairness)
- Prefer `ReadWriteLock` when reads vastly outnumber writes
- Use `StampedLock` (Java 8+) for even better read performance in optimistic reads
- Avoid nested locks — they risk deadlock; if unavoidable, acquire in a consistent global order
- Use `ConcurrentHashMap`, `CopyOnWriteArrayList`, etc. instead of manual synchronization where possible

## Pitfalls

- **Deadlock** — two threads each hold a lock the other needs. Prevention: fixed lock ordering, lock timeout, deadlock detection
- **Starvation** — a thread never gets the lock because others keep taking it. Use fair locks
- **Livelock** — threads keep yielding to each other without making progress
- **Priority inversion** — a low-priority thread holds a lock needed by a high-priority thread. Solved by priority inheritance
- **Lock contention** — threads spend more time waiting than working. Reduce critical section size, use lock striping
- **Forgetting to unlock** — leads to deadlock or resource leak. Always use `try`/`finally`
- **Double-checked locking without volatile** — broken in multi-threaded contexts (fix: `volatile` or `AtomicReference`)
