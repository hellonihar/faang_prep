# Factory Method

Defines an interface for creating an object but lets subclasses decide which class to instantiate. Lets a class defer instantiation to subclasses.

## Example

```java
abstract class Logistics {
    public void planDelivery() {
        Transport t = createTransport();
        t.deliver();
    }
    protected abstract Transport createTransport();
}

class RoadLogistics extends Logistics {
    protected Transport createTransport() { return new Truck(); }
}

class SeaLogistics extends Logistics {
    protected Transport createTransport() { return new Ship(); }
}

interface Transport { void deliver(); }
class Truck implements Transport { public void deliver() { /* by road */ } }
class Ship implements Transport { public void deliver() { /* by sea */ } }
```

## Best Practices

- Use when a class cannot anticipate the type of objects it must create
- Use to localize product creation logic in subclasses
- Parameterized factory methods can return different types based on input

## Pitfalls

- Can lead to many small subclasses just to vary product creation
- May become overly complex if the hierarchy grows deep
- Not needed if there's only one concrete product
