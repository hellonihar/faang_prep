# Linked Lists

Linear collection of nodes where each node points to the next (and optionally previous) node. No contiguous memory requirement.

## Types

| Type         | Forward | Backward | Memory |
| ------------ | ------- | -------- | ------ |
| Singly       | ✅      | ❌       | 1 ptr  |
| Doubly       | ✅      | ✅       | 2 ptrs |
| Circular     | ✅      | varies   | varies |

**Time Complexity**

| Operation | Singly | Doubly |
| --------- | ------ | ------ |
| Access    | O(n)   | O(n)   |
| Search    | O(n)   | O(n)   |
| Insert*   | O(1)   | O(1)   |
| Delete*   | O(1)   | O(1)   |

\* At head or tail given a reference to the node. Delete at tail (singly) is O(n).

## Example

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

// Singly linked list — reversed
ListNode reverse(ListNode head) {
    ListNode prev = null;
    while (head != null) {
        ListNode next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
```

## Best Practices

- Use when frequent insert/delete at arbitrary positions (not just ends)
- Use over arrays when size is unknown and grows unpredictably (but `ArrayList` often wins due to cache locality)
- Two-pointer technique (slow/fast) for detecting cycles, finding middle
- Dummy head node simplifies edge cases (empty list, single element)

## Pitfalls

- No O(1) random access — never use if indexing is frequent
- Cache-unfriendly — nodes are scattered in memory unlike arrays
- Extra memory per element (1–2 pointers overhead)
- Singly linked cannot traverse backwards — use doubly if needed
- Garbage collection pressure (many small objects)
