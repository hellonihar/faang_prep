# Visitor

Lets you separate algorithms from the objects they operate on. Adds new operations to existing object structures without modifying the structures.

## Example

```java
interface Shape {
    void accept(Visitor visitor);
}

class Circle implements Shape {
    double radius;
    Circle(double r) { this.radius = r; }
    public void accept(Visitor v) { v.visit(this); }
}

class Rectangle implements Shape {
    double width, height;
    Rectangle(double w, double h) { this.width = w; this.height = h; }
    public void accept(Visitor v) { v.visit(this); }
}

interface Visitor {
    void visit(Circle circle);
    void visit(Rectangle rectangle);
}

class AreaCalculator implements Visitor {
    private double totalArea;

    public void visit(Circle c) { totalArea += Math.PI * c.radius * c.radius; }
    public void visit(Rectangle r) { totalArea += r.width * r.height; }

    double getTotalArea() { return totalArea; }
}

class XMLExporter implements Visitor {
    private StringBuilder sb = new StringBuilder();

    public void visit(Circle c) {
        sb.append("<circle radius=\"").append(c.radius).append("\"/>\n");
    }
    public void visit(Rectangle r) {
        sb.append("<rectangle width=\"").append(r.width)
          .append("\" height=\"").append(r.height).append("\"/>\n");
    }

    String getXML() { return sb.toString(); }
}

// Usage
List<Shape> shapes = List.of(new Circle(5), new Rectangle(2, 3));
AreaCalculator calc = new AreaCalculator();
for (var s : shapes) s.accept(calc);
System.out.println(calc.getTotalArea()); // ~92.54
```

## Best Practices

- Use when you need to perform operations across a stable object hierarchy that change frequently
- Use when many unrelated operations need to be applied to objects without polluting their classes
- Double dispatch — the correct method is chosen based on both the element and the visitor type

## Pitfalls

- Adding a new element type requires changing all visitors (violates OCP)
- Can break encapsulation — visitors may need access to element internals (use public getters or package-private access)
- Overkill if the object hierarchy changes frequently (add element vs add operation trade-off)
