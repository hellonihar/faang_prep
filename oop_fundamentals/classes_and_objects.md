# Classes and Objects

## Class

A class is a blueprint or template that defines the structure (fields) and behavior (methods) that objects of that type will have. It is a compile-time concept.

```java
class Car {
    // Fields (state)
    String make;
    String model;
    int year;

    // Constructor
    Car(String make, String model, int year) {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    // Method (behavior)
    void start() {
        System.out.println(make + " " + model + " is starting");
    }
}
```

## Object

An object is an instance of a class — a concrete entity created at runtime with its own set of values for the fields defined by the class.

```java
Car myCar = new Car("Toyota", "Camry", 2020);
Car yourCar = new Car("Honda", "Civic", 2022);

myCar.start(); // Toyota Camry is starting
yourCar.start(); // Honda Civic is starting
```

## Key Differences

| Aspect      | Class                | Object                 |
| ----------- | -------------------- | ---------------------- |
| Nature      | Blueprint / template | Instance / concrete    |
| Memory      | No memory allocated  | Allocated on heap      |
| Existence   | Compile-time         | Runtime                |
| Count       | One per type         | Many per class         |
| State       | None (defines shape) | Own set of field values |

## Anatomy of an Object

- **Identity** — unique reference (memory address or handle)
- **State** — current values of all its fields
- **Behavior** — what actions the object can perform via its methods
