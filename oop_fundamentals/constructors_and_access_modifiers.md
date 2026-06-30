# Constructors and Access Modifiers

## Constructors

A constructor is a special method that initializes a newly created object. It has the same name as the class and no return type.

```java
class Student {
    String name;
    int age;

    // Default constructor (provided implicitly if none defined)
    Student() {
        this.name = "Unknown";
        this.age = 0;
    }

    // Parameterized constructor
    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Copy constructor
    Student(Student other) {
        this.name = other.name;
        this.age = other.age;
    }
}
```

### Key Points

- Called automatically with `new`
- Can be overloaded (multiple constructors with different parameters)
- If no constructor is defined, Java/C++/C# provide a default no-arg constructor
- `super()` calls parent constructor (must be first statement)
- Constructor chaining — `this(args)` calls another constructor in the same class

---

## Access Modifiers

Access modifiers control visibility of classes, methods, and fields.

| Modifier    | Class | Package | Subclass | World |
| ----------- | ----- | ------- | -------- | ----- |
| `public`    | ✅    | ✅      | ✅       | ✅    |
| `protected` | ✅    | ✅      | ✅       | ❌    |
| default     | ✅    | ✅      | ❌       | ❌    |
| `private`   | ✅    | ❌      | ❌       | ❌    |

```java
public class Example {
    public int a;       // accessible everywhere
    protected int b;    // accessible in package + subclasses
    int c;              // package-private (default)
    private int d;      // accessible only within this class

    public void pub() { }
    protected void prot() { }
    void def() { }
    private void priv() { }
}
```

### Best Practices

- Fields should almost always be `private` (encapsulation)
- Expose behavior via `public` methods
- Use `protected` for hooks that subclasses may override
- Use default (package-private) for internal package helpers
