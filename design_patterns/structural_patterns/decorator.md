# Decorator

Attaches additional responsibilities to an object dynamically. Provides a flexible alternative to subclassing for extending functionality.

## Example

```java
interface Coffee {
    double cost();
    String description();
}

class SimpleCoffee implements Coffee {
    public double cost() { return 5.0; }
    public String description() { return "Coffee"; }
}

abstract class CoffeeDecorator implements Coffee {
    protected Coffee wrapped;
    CoffeeDecorator(Coffee c) { this.wrapped = c; }
    public double cost() { return wrapped.cost(); }
    public String description() { return wrapped.description(); }
}

class Milk extends CoffeeDecorator {
    Milk(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 1.5; }
    public String description() { return wrapped.description() + ", Milk"; }
}

class Sugar extends CoffeeDecorator {
    Sugar(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 0.5; }
    public String description() { return wrapped.description() + ", Sugar"; }
}

// Usage
Coffee c = new Sugar(new Milk(new SimpleCoffee()));
System.out.println(c.description() + " = $" + c.cost()); // Coffee, Milk, Sugar = $7.0
```

## Best Practices

- Use when you need to add responsibilities to objects without affecting others
- Use when subclassing would lead to an explosion of subclasses (n² combinations)
- Keep decorators lightweight — each should add one focused behavior

## Pitfalls

- Many small classes that are hard to debug
- Object identity breaks — `equals()` based on reference fails since the wrapped object is different
- Layering order may matter if decorators are not commutative
- More complex to remove a decorator at runtime than to simply not apply it
