# Composite

Composes objects into tree structures to represent part-whole hierarchies. Lets clients treat individual objects and compositions uniformly.

## Example

```java
interface Component {
    void render();
    double getPrice();
}

class Leaf implements Component {
    private String name;
    private double price;

    Leaf(String name, double price) { this.name = name; this.price = price; }

    public void render() { System.out.println("  " + name); }
    public double getPrice() { return price; }
}

class Container implements Component {
    private String name;
    private List<Component> children = new ArrayList<>();

    Container(String name) { this.name = name; }

    void add(Component c) { children.add(c); }

    public void render() {
        System.out.println(name);
        for (var c : children) c.render();
    }

    public double getPrice() {
        return children.stream().mapToDouble(Component::getPrice).sum();
    }
}

// Usage
Container box = new Container("Gift Box");
box.add(new Leaf("Toy Car", 29.99));
box.add(new Leaf("Chocolates", 14.99));
box.render();
System.out.println("Total: $" + box.getPrice());
```

## Best Practices

- Use when objects form a tree hierarchy (e.g., UI widgets, file systems, organizational charts)
- The base component type should define common operations for both leaves and containers
- Keep the interface minimal — add child management only in the container class

## Pitfalls

- Can violate ISP if the base interface includes methods irrelevant to leaves (e.g., `addChild` on a leaf) — throw `UnsupportedOperationException` or restrict child mgmt to containers
- Overgeneralization — not every tree-like structure benefits from Composite
- Type safety is traded for uniformity
