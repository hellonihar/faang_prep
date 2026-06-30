# Graphs

Non-linear data structure consisting of vertices (nodes) and edges (connections). Models relationships between entities.

## Types

| Type          | Edges                | Direction |
| ------------- | -------------------- | --------- |
| Directed      | One-way              | ✅        |
| Undirected    | Two-way              | ❌        |
| Weighted      | Has cost/distance    | varies    |
| Unweighted    | Equal cost           | varies    |
| Cyclic        | Contains cycles      | varies    |
| Acyclic       | No cycles            | varies    |
| DAG           | Directed + Acyclic   | ✅        |

**Time Complexity**

| Algorithm         | Adjacency Matrix | Adjacency List |
| ----------------- | ---------------- | -------------- |
| BFS / DFS         | O(V²)            | O(V + E)       |
| Dijkstra          | O(V²)            | O((V+E) log V) |
| Bellman-Ford      | O(V·E)           | O(V·E)         |
| Floyd-Warshall    | O(V³)            | O(V³)          |

## Example

```java
// Adjacency list representation
class Graph {
    private Map<Integer, List<int[]>> adj = new HashMap<>();

    void addEdge(int u, int v, int weight) {
        adj.computeIfAbsent(u, k -> new ArrayList<>()).add(new int[]{v, weight});
    }

    // BFS
    void bfs(int start) {
        Queue<Integer> queue = new LinkedList<>();
        Set<Integer> visited = new HashSet<>();
        queue.offer(start);
        visited.add(start);
        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int[] edge : adj.getOrDefault(u, List.of())) {
                int v = edge[0];
                if (!visited.contains(v)) {
                    visited.add(v);
                    queue.offer(v);
                }
            }
        }
    }

    // DFS (iterative)
    void dfs(int start) {
        Deque<Integer> stack = new ArrayDeque<>();
        Set<Integer> visited = new HashSet<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int u = stack.pop();
            if (visited.contains(u)) continue;
            visited.add(u);
            for (int[] edge : adj.getOrDefault(u, List.of())) {
                stack.push(edge[0]);
            }
        }
    }
}
```

## Best Practices

- Choose representation wisely: adjacency matrix for dense graphs (V² ≈ E), adjacency list for sparse (most real-world)
- Use adjacency list for most problems — space-efficient and fast for traversals
- Union-Find (Disjoint Set) for cycle detection in undirected graphs and connected components
- Topological sort for DAGs (dependency resolution, build systems)
- BFS for shortest path in unweighted graphs; Dijkstra for weighted non-negative; Bellman-Ford for negative weights

## Pitfalls

- Adjacency matrix uses O(V²) memory — infeasible for large graphs (10k+ vertices)
- BFS/DFS recursion can overflow on deep graphs — use iterative approach
- Dijkstra fails with negative edge weights — use Bellman-Ford
- Don't forget to mark visited nodes in BFS/DFS — otherwise infinite loops
- Directed vs undirected changes edge storage (add one or both directions)
