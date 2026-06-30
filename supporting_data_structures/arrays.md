# Arrays

Contiguous block of memory storing elements of the same type. Provides O(1) random access by index.

## Time Complexity

| Operation | Average | Worst |
| --------- | ------- | ----- |
| Access    | O(1)    | O(1)  |
| Search    | O(n)    | O(n)  |
| Insert*   | O(n)    | O(n)  |
| Delete*   | O(n)    | O(n)  |

\* At beginning or middle — requires shifting elements. Append is O(1) amortized (dynamic array).

## Example

```java
// Static array
int[] arr = new int[5];
arr[0] = 10;

// Dynamic array (ArrayList)
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3));
list.add(4);          // amortized O(1)
list.remove(0);       // O(n) — shift left
list.contains(3);     // O(n)
```

## Best Practices

- Use arrays when size is fixed and known upfront
- Use `ArrayList`/`List` for dynamic sizing — grows by ~50-100% when full
- Prefer arrays of primitives over boxed objects for memory efficiency
- Access patterns matter — sequential access is cache-friendly (spatial locality)

## Pitfalls

- Insert/delete in the middle is expensive — use `LinkedList` or a different structure if frequent
- Arrays in Java know their length; C-style arrays require manual size tracking
- Resizing a dynamic array is O(n) — amortized across many inserts it's O(1), but individual inserts can be slow
- Bounds checking in safe languages prevents buffer overflows but adds minimal overhead
