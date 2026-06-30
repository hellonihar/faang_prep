# SOLID Principles

SOLID is a mnemonic acronym for five design principles intended to make software designs more understandable, flexible, and maintainable.

## S — Single Responsibility Principle (SRP)

> A class should have one, and only one, reason to change.

Each class should focus on a single responsibility or concern. High cohesion, low coupling.

**Bad:**
```java
class Report {
    void generate() { /* ... */ }
    void saveToFile() { /* ... */ }
    void print() { /* ... */ }
}
```

**Good:**
```java
class ReportGenerator { void generate() { /* ... */ } }
class ReportRepository { void save(Report r) { /* ... */ } }
class ReportPrinter { void print(Report r) { /* ... */ } }
```

---

## O — Open/Closed Principle (OCP)

> Software entities should be open for extension, but closed for modification.

Add new functionality by extending, not by changing existing code. Use abstraction/inheritance.

**Bad:**
```java
double area(Object[] shapes) {
    double total = 0;
    for (var s : shapes) {
        if (s instanceof Circle c) total += Math.PI * c.r * c.r;
        if (s instanceof Rect r) total += r.w * r.h;
    }
    return total;
}
```

**Good:**
```java
interface Shape { double area(); }
class Circle implements Shape {
    double r;
    public double area() { return Math.PI * r * r; }
}
class Rect implements Shape {
    double w, h;
    public double area() { return w * h; }
}
```

---

## L — Liskov Substitution Principle (LSP)

> Subtypes must be substitutable for their base types.

Derived classes must be usable wherever base classes are used, without altering the correctness of the program.

**Bad:**
```java
class Rectangle {
    int w, h;
    void setW(int w) { this.w = w; }
    void setH(int h) { this.h = h; }
}
class Square extends Rectangle {
    void setW(int w) { super.setW(w); super.setH(w); }
    void setH(int h) { super.setW(h); super.setH(h); }
}
// Client breaks: sets w=5, h=10, expects area=50 but gets 100
```

**Good:** Prefer composition or a common abstract shape instead of violating LSP.

---

## I — Interface Segregation Principle (ISP)

> No client should be forced to depend on methods it does not use.

Keep interfaces small and focused. Many client-specific interfaces are better than one general-purpose interface.

**Bad:**
```java
interface Worker { void work(); void eat(); }
class Robot implements Worker {
    public void work() { /* ... */ }
    public void eat() { throw new UnsupportedOperationException(); }
}
```

**Good:**
```java
interface Workable { void work(); }
interface Eatable { void eat(); }
class Robot implements Workable {
    public void work() { /* ... */ }
}
```

---

## D — Dependency Inversion Principle (DIP)

> Depend on abstractions, not on concretions.

High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Bad:**
```java
class LightBulb { void turnOn() { /* ... */ } }
class Switch {
    private LightBulb bulb = new LightBulb();
    void operate() { bulb.turnOn(); }
}
```

**Good:**
```java
interface Switchable { void turnOn(); }
class LightBulb implements Switchable { public void turnOn() { /* ... */ } }
class Switch {
    private Switchable device;
    Switch(Switchable d) { this.device = d; }
    void operate() { device.turnOn(); }
}
```
