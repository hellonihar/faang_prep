# Prototype

Creates new objects by copying an existing object (a prototype) rather than calling a constructor.

## Example

```java
abstract class Shape implements Cloneable {
    int x, y;
    String color;

    Shape(Shape source) {
        this.x = source.x;
        this.y = source.y;
        this.color = source.color;
    }

    public abstract Shape clone();
}

class Circle extends Shape {
    int radius;

    Circle(Circle source) {
        super(source);
        this.radius = source.radius;
    }

    public Circle clone() { return new Circle(this); }
}

class Rectangle extends Shape {
    int width, height;

    Rectangle(Rectangle source) {
        super(source);
        this.width = source.width;
        this.height = source.height;
    }

    public Rectangle clone() { return new Rectangle(this); }
}

// Usage
Circle original = new Circle();
original.radius = 5;
Circle copy = original.clone();
```

## Best Practices

- Use when object creation is expensive (e.g., database fetch) and you need many similar objects
- Prefer copy constructors over `Cloneable` in Java (Cloneable is broken — no `clone()` in interface, returns `Object`)
- Support deep copy when the object contains mutable references

## Pitfalls

- Deep vs shallow copy must be handled carefully for reference fields
- `Cloneable` in Java is a marker interface with no `clone()` method — use copy constructors or a `copy()` method instead
- Cloning circular references is tricky
