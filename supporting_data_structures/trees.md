# Trees

Hierarchical data structure with a root node and child subtrees. Each node has at most one parent.

## Types

| Type         | Property                                          |
| ------------ | ------------------------------------------------- |
| Binary Tree  | Each node has ≤ 2 children                        |
| BST          | Left < parent < Right                             |
| AVL Tree     | Self-balancing BST (height diff ≤ 1)              |
| Red-Black    | Self-balancing BST (color-based balancing)        |
| N-ary Tree   | Each node can have up to N children               |
| Trie         | Tree over characters (prefix matching)            |

**Time Complexity**

| Operation | BST (avg) | BST (worst) | AVL / Red-Black |
| --------- | --------- | ----------- | --------------- |
| Search    | O(log n)  | O(n)        | O(log n)        |
| Insert    | O(log n)  | O(n)        | O(log n)        |
| Delete    | O(log n)  | O(n)        | O(log n)        |

## Example

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

// BST search
TreeNode search(TreeNode root, int target) {
    if (root == null || root.val == target) return root;
    return target < root.val ? search(root.left, target) : search(root.right, target);
}

// In-order traversal (sorted for BST)
void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}

// TreeMap / TreeSet (Red-Black tree)
TreeMap<Integer, String> map = new TreeMap<>();
map.put(3, "three");
map.put(1, "one");
map.put(2, "two");
// Iterates in sorted order: 1→one, 2→two, 3→three
```

## Best Practices

- Use BST/balanced trees when you need ordered data with log-time operations
- Use recursion for traversal (but watch for stack overflow on deep trees — use iterative stack/queue)
- Tree traversals: pre-order (root first), in-order (sorted for BST), post-order (children first), level-order (BFS)
- `TreeMap`/`TreeSet` for sorted map/set with log-time operations

## Pitfalls

- Unbalanced BST degrades to O(n) — always use a balanced variant (AVL, Red-Black) unless data is random
- Recursive solutions risk stack overflow on deep trees (consider iterative approaches)
- Deleting from a BST with two children is non-trivial (find in-order successor/predecessor)
- Tree structure is more complex to serialize/deserialize than arrays or lists
