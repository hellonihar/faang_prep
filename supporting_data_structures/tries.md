# Tries (Prefix Trees)

A tree-like data structure for storing strings where each node represents a character. Paths from root to leaf represent words or prefixes.

**Time Complexity**

| Operation | Complexity |
| --------- | ---------- |
| Insert    | O(L)       |
| Search    | O(L)       |
| Prefix    | O(L)       |
| Delete    | O(L)       |

Where L = length of the word.

## Example

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isWord;
}

class Trie {
    private TrieNode root = new TrieNode();

    void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isWord = true;
    }

    boolean search(String word) {
        TrieNode node = traverse(word);
        return node != null && node.isWord;
    }

    boolean startsWith(String prefix) {
        return traverse(prefix) != null;
    }

    private TrieNode traverse(String s) {
        TrieNode node = root;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }
}
```

## Common Use Cases

- Auto-complete / predictive text
- Spell checkers
- IP routing (longest prefix match)
- Word search in a grid (Boggle solver)
- Dictionary with prefix queries

## Best Practices

- Use when you need fast prefix-based lookups (O(L) vs O(n·L) for hash set)
- Compress long chains with no branching into a single node (Radix Tree / Patricia Trie)
- For non-alphabetic keys, use a hash map for children instead of an array
- Memory optimization: use a single array of nodes instead of per-node arrays

## Pitfalls

- Memory-heavy — each node holds an array of 26 references (or hash map overhead)
- Not efficient for small, unrelated sets of strings — HashSet is simpler and faster
- Deletion requires cleanup of unreferenced nodes to avoid memory leaks
- Case sensitivity and Unicode characters increase complexity
