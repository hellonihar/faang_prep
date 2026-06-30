# Heaps

A complete binary tree where each node is ≤ (Min-Heap) or ≥ (Max-Heap) its children. Used for priority queues.

**Time Complexity**

| Operation     | Complexity     |
| ------------- | -------------- |
| Peek (top)    | O(1)           |
| Insert (push) | O(log n)       |
| Delete (pop)  | O(log n)       |
| Build         | O(n)           |
| Heapify       | O(log n)       |

## Example

```java
// Min-Heap (default)
Queue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5);
minHeap.offer(1);
minHeap.offer(3);
int smallest = minHeap.poll(); // 1

// Max-Heap
Queue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
maxHeap.offer(5);
maxHeap.offer(1);
maxHeap.offer(3);
int largest = maxHeap.poll(); // 5

// Custom comparator
class Task {
    int priority;
    String name;
}
Queue<Task> taskQueue = new PriorityQueue<>(
    Comparator.comparingInt((Task t) -> t.priority).reversed()
);

// Manual heap operations (array-based)
void heapify(int[] arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest]) largest = left;
    if (right < n && arr[right] > arr[largest]) largest = right;

    if (largest != i) {
        int swap = arr[i]; arr[i] = arr[largest]; arr[largest] = swap;
        heapify(arr, n, largest);
    }
}
```

## Common Use Cases

- Priority queue (Dijkstra, A*, scheduling)
- Top K elements (maintain a Min-Heap of size K)
- Median in a stream (Max-Heap for lower half, Min-Heap for upper half)
- Heap sort — O(n log n), in-place
- Merging K sorted lists

## Best Practices

- Use `PriorityQueue` when you need the smallest/largest element repeatedly
- For top K largest, use a Min-Heap of size K (pop smallest when over capacity)
- For top K smallest, use a Max-Heap of size K
- Building a heap from an array is O(n) (heapify down), but inserting n elements one-by-one is O(n log n)
- In competitive programming, manual array-based heaps are often faster than library implementations

## Pitfalls

- `PriorityQueue` iterator does **not** iterate in sorted order — poll repeatedly instead
- Not thread-safe — use `PriorityBlockingQueue` for concurrent access
- Heap sort is not stable (relative order of equal elements may change)
- Java `PriorityQueue` does not support decrease-key — needed for Dijkstra; reinsert or use a custom indexed heap
