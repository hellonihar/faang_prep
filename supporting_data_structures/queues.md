# Queues

First-In-First-Out (FIFO) data structure. Elements are added (enqueue) at the rear and removed (dequeue) from the front.

**Time Complexity**

| Operation | Complexity |
| --------- | ---------- |
| Enqueue   | O(1)       |
| Dequeue   | O(1)       |
| Peek      | O(1)       |
| Search    | O(n)       |

## Types

| Type            | Description                                  |
| --------------- | -------------------------------------------- |
| Simple Queue    | Standard FIFO                                |
| Deque           | Insert/remove from both ends                 |
| Priority Queue  | Elements ordered by priority (not FIFO)      |
| Circular Queue  | Wraps around when end is reached             |
| Blocking Queue  | Thread-safe, blocks on empty/full (concurrency) |

## Example

```java
// Queue
Queue<Integer> queue = new LinkedList<>();
queue.offer(1);   // enqueue
queue.offer(2);
int front = queue.peek();   // 1
int val = queue.poll();     // 1 (dequeue)

// Deque
Deque<Integer> deque = new ArrayDeque<>();
deque.addFirst(1);
deque.addLast(2);
int first = deque.removeFirst();
int last = deque.removeLast();

// Priority Queue (Min-Heap by default)
Queue<Integer> pq = new PriorityQueue<>();
pq.offer(5);
pq.offer(1);
pq.offer(3);
int smallest = pq.poll(); // 1

// Max-Heap
Queue<Integer> maxPq = new PriorityQueue<>(Comparator.reverseOrder());
maxPq.offer(5); maxPq.offer(1);
int largest = maxPq.poll(); // 5
```

## Best Practices

- Use `LinkedList` for a standard FIFO queue; `ArrayDeque` is faster (no node objects)
- Use `PriorityQueue` when elements need processing by priority (Dijkstra, Huffman, scheduling)
- BFS uses a queue — enqueue neighbors, dequeue to process
- Circular queues are ideal for fixed-size buffers (ring buffers)

## Pitfalls

- `PriorityQueue` does **not** guarantee order for equal-priority elements
- `LinkedList` as a queue creates many node objects (GC pressure) — `ArrayDeque` is usually faster
- Polling from an empty queue returns `null` — always check or handle `NoSuchElementException`
- Blocking queues add overhead — don't use if you don't need thread safety
