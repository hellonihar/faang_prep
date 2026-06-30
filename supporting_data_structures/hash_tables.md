# Hash Tables

Stores key-value pairs and uses a hash function to compute an index into an array of buckets. Provides near O(1) lookups.

**Time Complexity**

| Operation | Average | Worst        |
| --------- | ------- | ------------ |
| Get       | O(1)    | O(n)         |
| Put       | O(1)    | O(n)         |
| Delete    | O(1)    | O(n)         |
| Contains  | O(1)    | O(n)         |

Worst case occurs when many keys hash to the same bucket (hash collision).

## Example

```java
// HashMap
Map<String, Integer> map = new HashMap<>();
map.put("apple", 5);
map.put("banana", 3);
int val = map.get("apple");       // 5
int def = map.getOrDefault("grape", 0); // 0

// Iteration
for (var entry : map.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}

// HashSet (backed by HashMap)
Set<String> set = new HashSet<>(Arrays.asList("a", "b", "c"));
boolean hasA = set.contains("a"); // true
```

## Hash Collision Resolution

| Method      | Description                                | Trade-off                     |
| ----------- | ------------------------------------------ | ----------------------------- |
| Chaining    | Each bucket holds a linked list / tree     | Extra memory, cache misses    |
| Open Addressing | Probe for next empty slot              | Better cache, clustering risk |
| Robin Hood  | Shift richer entries to reduce variance    | More complex, fairer spread   |

## Best Practices

- Use when you need O(1) average lookups by key
- Always override `hashCode()` and `equals()` together (Java) — contract violation breaks behavior
- Set initial capacity if you know approximate size to avoid excessive resizing
- Load factor (default 0.75) trades space for time — lower = faster but more memory
- Use `EnumMap` for enum keys (array-backed, faster)

## Pitfalls

- No ordering guarantees — use `LinkedHashMap` for insertion order, `TreeMap` for sorted
- Poor hash function causes collisions and degrades to O(n)
- Not thread-safe — use `ConcurrentHashMap` for concurrent access
- Mutable keys are dangerous — if a key's hashCode changes after insertion, it's lost
- Resizing is expensive (O(n)) — occurs when load factor is exceeded
