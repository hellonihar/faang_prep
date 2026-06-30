# Sets

An unordered collection of unique elements. Used to test membership, eliminate duplicates, and perform set operations.

**Time Complexity**

| Implementation | Insert | Delete | Contains | Order |
| -------------- | ------ | ------ | -------- | ----- |
| HashSet        | O(1)*  | O(1)*  | O(1)*    | None  |
| LinkedHashSet  | O(1)*  | O(1)*  | O(1)*    | Insertion |
| TreeSet        | O(log n) | O(log n) | O(log n) | Sorted |
| BitSet         | O(1)   | O(1)   | O(1)     | Index |

\* Assuming good hash distribution. Worst case O(n).

## Example

```java
// HashSet — O(1) average, no order
Set<String> set = new HashSet<>();
set.add("apple");
set.add("banana");
boolean has = set.contains("apple"); // true

// LinkedHashSet — maintains insertion order
Set<Integer> linkedSet = new LinkedHashSet<>();
linkedSet.add(3);
linkedSet.add(1);
linkedSet.add(2);
// iterates: 3, 1, 2

// TreeSet — sorted order (Red-Black tree)
TreeSet<Integer> treeSet = new TreeSet<>(Arrays.asList(5, 1, 3, 2, 4));
treeSet.first();     // 1
treeSet.last();      // 5
treeSet.lower(3);    // 2 (strictly less)
treeSet.higher(3);   // 4 (strictly greater)
treeSet.subSet(2, 5); // [2, 3, 4]

// BitSet — compact for integer ranges
BitSet bs = new BitSet(100);
bs.set(42);
bs.set(50);
boolean has42 = bs.get(42); // true

// Set operations
Set<Integer> a = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> b = new HashSet<>(Arrays.asList(2, 3, 4));

Set<Integer> union = new HashSet<>(a);
union.addAll(b);                // [1, 2, 3, 4]

Set<Integer> intersection = new HashSet<>(a);
intersection.retainAll(b);      // [2, 3]

Set<Integer> difference = new HashSet<>(a);
difference.removeAll(b);        // [1]
```

## Best Practices

- Use `HashSet` as default when order doesn't matter
- Use `TreeSet` when you need sorted elements or range queries (ceiling, floor, subSet)
- Use `LinkedHashSet` when insertion order must be preserved
- Use `BitSet` for dense integer ranges (flags, compression)
- Always implement `hashCode()` and `equals()` together when storing custom objects in HashSet

## Pitfalls

- Mutable elements in a set can break invariants — if an element's hashCode changes, it's "lost" in the set
- `HashSet` allows exactly one `null` element; `TreeSet` throws `NullPointerException` if comparator doesn't handle null
- `TreeSet` requires elements to be `Comparable` or a `Comparator` — otherwise ClassCastException
- `BitSet` is not thread-safe; wrap with `synchronizedSet` or use atomic bit manipulation
