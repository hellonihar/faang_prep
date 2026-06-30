# Cache (LRU)

## Requirements

- Fixed capacity cache that evicts least recently used items when full
- `get(key)` — return value if present, else null; mark key as recently used
- `put(key, value)` — insert/update; if full, evict LRU entry
- All operations O(1)
- Thread-safe (optional but expected for production)
- Support TTL (time-to-live) expiry
- Cache statistics: hit count, miss count, eviction count

## Core Classes

```
LRUCache<K, V>
 ├── capacity: int
 ├── cache: Map<K, Node<K, V>>
 ├── head: Node (most recently used)
 ├── tail: Node (least recently used)
 ├── ttlMillis: long (optional, 0 = no expiry)
 ├── hitCount: AtomicLong
 ├── missCount: AtomicLong
 └── evictionCount: AtomicLong

Node<K, V>
 ├── key: K
 ├── value: V
 ├── prev: Node
 ├── next: Node
 └── createdAt: long (epoch millis for TTL check)

LRUCache<K, V>
 ├── get(key): V
 │   ├── if node exists AND not expired → move to head, increment hitCount
 │   ├── if node exists AND expired → remove node, increment missCount
 │   └── if node doesn't exist → increment missCount, return null
 │
 ├── put(key, value): void
 │   ├── if key exists → update value, move to head
 │   ├── if at capacity → remove tail (LRU), evictionCount++
 │   └── create new node, add to head
 │
 ├── evictExpired(): void
 │   └── Scan from tail backward, remove expired entries (lazy cleanup)
 │
 └── getStats(): CacheStats

// Thread-safe wrapper
SynchronizedLRUCache<K, V>
 ├── delegates to LRUCache with synchronized methods
 └── Or use ReentrantReadWriteLock (better concurrency)

// Alternative — LinkedHashMap based (simpler)
class LinkedHashLRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

## Key Design Decisions

- **Doubly linked list + HashMap** — O(1) get and put
  - HashMap provides O(1) key lookup to the node
  - Doubly linked list maintains access order (head = MRU, tail = LRU)
  - Move-to-head on access; remove-from-tail on eviction
- Lazy TTL eviction — check TTL on `get()`, periodic cleanup thread for stale entries
- Thread safety: `ReadWriteLock` (read lock for get, write lock for put) or `synchronized`
- `LinkedHashMap` variant built into Java — `accessOrder=true` + override `removeEldestEntry`
- Custom implementation preferred for TTL support and statistics

## Implementation Detail

```
put(key, value):
    1. If key exists → update node value, move to head
    2. If at capacity → remove tail.prev (LRU), remove from map
    3. Create new node, add after head, put in map

get(key):
    1. Lookup node in map
    2. If null → miss, return null
    3. If TTL expired → remove node, return null
    4. Move node to head (detach + reattach)
    5. Return value
```

## Edge Cases

- Capacity 0 or 1 → no-op or single-entry cache
- Same key `put` multiple times → update value, move to head (not duplicate)
- `put` with null value → depends on requirements (allow null or treat as delete)
- TTL = 0 → infinite TTL (no expiry)
- Concurrent access → race on move-to-head; must be synchronized
- Evicting expired entries when cache is not full → lazy eviction is fine; active cleanup runs periodically
- Cache stampede → multiple threads trying to compute same key simultaneously → use `computeIfAbsent` with locking per key
