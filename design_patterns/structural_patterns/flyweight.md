# Flyweight

Reduces memory usage by sharing as much data as possible with similar objects. Separates intrinsic (shared) state from extrinsic (context-dependent) state.

## Example

```java
// Intrinsic state — shared
class TreeType {
    private String name;
    private String color;
    private String texture;

    TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    void draw(int x, int y) {
        System.out.println("Drawing " + name + " at (" + x + "," + y + ")");
    }
}

// Flyweight factory
class TreeFactory {
    private static Map<String, TreeType> types = new HashMap<>();

    static TreeType getTreeType(String name, String color, String texture) {
        String key = name + "|" + color + "|" + texture;
        types.putIfAbsent(key, new TreeType(name, color, texture));
        return types.get(key);
    }
}

// Extrinsic state — context-specific
class Tree {
    private int x, y;
    private TreeType type;

    Tree(int x, int y, TreeType type) {
        this.x = x; this.y = y; this.type = type;
    }

    void draw() { type.draw(x, y); }
}

// Usage
class Forest {
    private List<Tree> trees = new ArrayList<>();

    void plantTree(int x, int y, String name, String color, String texture) {
        TreeType type = TreeFactory.getTreeType(name, color, texture);
        trees.add(new Tree(x, y, type));
    }
}
```

## Best Practices

- Use when memory is a concern and you have many duplicate objects
- Identify intrinsic state (shared) vs extrinsic state (computed/context)
- Separate intrinsic state into its own class and cache instances in a factory

## Pitfalls

- Adds complexity for marginal gain if objects are not duplicated at scale
- Switching from extrinsic to intrinsic state (or vice versa) may require redesign
- Thread safety needed if the shared pool is accessed concurrently
- Premature optimization — measure memory usage first
