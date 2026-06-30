# Inheritance

Inheritance is a mechanism where one class (child/subclass) derives the fields and methods of another class (parent/superclass). It promotes code reuse and establishes an "is-a" relationship.

## Key Ideas

- **Code reuse** — subclasses inherit common behavior from a parent
- **Extensibility** — subclasses can override or add functionality
- **Polymorphism** — subclasses can be treated as instances of the parent type

## Syntax

```java
class Animal {
    void eat() { System.out.println("This animal eats food"); }
}

class Dog extends Animal {
    void bark() { System.out.println("Woof!"); }
    // Override parent behavior
    @Override
    void eat() { System.out.println("Dog eats kibble"); }
}
```

## "is-a" Test

Inheritance should only be used when the subclass truly *is a* subtype:

- `Dog extends Animal` — ✅ Dog is an Animal
- `Circle extends Shape` — ✅ Circle is a Shape
- `Manager extends Employee` — ✅ Manager is an Employee

## Composition over Inheritance

Prefer composition (has-a) when the relationship is not a true subtype:

```java
// ❌ Inheritance misuse
class Car extends Engine { /* ... */ }

// ✅ Composition
class Car {
    private Engine engine;
    Car(Engine engine) { this.engine = engine; }
}
```

## Key Rules

- Java/C#: single inheritance for classes, multiple inheritance for interfaces
- C++: multiple inheritance for classes (with virtual base classes)
- Avoid deep inheritance hierarchies (max 2–3 levels)
- Favor composition for sharing behavior across unrelated classes
