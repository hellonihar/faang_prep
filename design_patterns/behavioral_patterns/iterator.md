# Iterator

Provides a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

## Example

```java
interface Iterator<T> {
    boolean hasNext();
    T next();
}

class ArrayIterator<T> implements Iterator<T> {
    private T[] items;
    private int position;

    ArrayIterator(T[] items) { this.items = items; }

    public boolean hasNext() { return position < items.length; }
    public T next() { return items[position++]; }
}

interface IterableCollection<T> {
    Iterator<T> createIterator();
}

class ArrayList<T> implements IterableCollection<T> {
    private T[] items;

    ArrayList(T[] items) { this.items = items.clone(); }
    public Iterator<T> createIterator() { return new ArrayIterator<>(items); }
}

// Usage
ArrayList<String> list = new ArrayList<>(new String[]{"A", "B", "C"});
Iterator<String> it = list.createIterator();
while (it.hasNext()) System.out.println(it.next());
```

## Best Practices

- Use to hide different traversal algorithms behind a uniform interface
- Multiple iterators can traverse the same collection independently
- Consider making iterators fail-fast (throw `ConcurrentModificationException` if collection changes during iteration)
- Use language built-in iterators (`Iterable`/`Iterator` in Java, `IEnumerable`/`IEnumerator` in C#) instead of rolling your own

## Pitfalls

- Iteration order may change if the underlying collection is modified
- Not all collections guarantee deterministic order (e.g., `HashSet`)
- Bidirectional iteration adds complexity (e.g., `ListIterator`)
