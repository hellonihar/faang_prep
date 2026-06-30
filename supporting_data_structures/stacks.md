# Stacks

Last-In-First-Out (LIFO) data structure. Elements are added (push) and removed (pop) from the top.

**Time Complexity**

| Operation | Complexity |
| --------- | ---------- |
| Push      | O(1)       |
| Pop       | O(1)       |
| Peek      | O(1)       |
| Search    | O(n)       |

## Example

```java
// Using Deque — preferred over Stack class (legacy, synchronized)
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.push(2);
stack.push(3);

int top = stack.peek();   // 3
int popped = stack.pop(); // 3
boolean empty = stack.isEmpty(); // false
```

## Common Use Cases

- Function call stack (recursion)
- Undo/redo in editors
- Expression evaluation (postfix, prefix)
- Balanced parentheses / brackets validation
- DFS on a graph or tree
- Backtracking algorithms

## Best Practices

- Use `ArrayDeque` instead of `Stack` in Java (Stack extends Vector, synchronized overhead)
- In C++, use `std::stack` with underlying `deque` by default
- For recursion-heavy problems, consider an explicit stack to avoid stack overflow

## Pitfalls

- Thread-safe stacks (like Java's `Stack`) carry synchronization overhead for single-threaded use
- Stack overflow from deep recursion — convert to iterative with explicit stack
- No random access — must pop to inspect elements below top
