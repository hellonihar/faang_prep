# Builder

Separates the construction of a complex object from its representation so that the same construction process can create different representations.

## Example

```java
class House {
    private int windows;
    private int doors;
    private boolean hasPool;
    private boolean hasGarage;

    private House(HouseBuilder builder) {
        this.windows = builder.windows;
        this.doors = builder.doors;
        this.hasPool = builder.hasPool;
        this.hasGarage = builder.hasGarage;
    }

    static class HouseBuilder {
        private int windows;
        private int doors;
        private boolean hasPool;
        private boolean hasGarage;

        HouseBuilder withWindows(int n) { this.windows = n; return this; }
        HouseBuilder withDoors(int n) { this.doors = n; return this; }
        HouseBuilder withPool() { this.hasPool = true; return this; }
        HouseBuilder withGarage() { this.hasGarage = true; return this; }
        House build() { return new House(this); }
    }
}

// Usage
House h = new House.HouseBuilder()
    .withWindows(4)
    .withDoors(2)
    .withPool()
    .build();
```

## Best Practices

- Use when an object requires many optional parameters or complex construction steps
- Make the builder a static inner class of the product
- Return `this` from setter methods for fluent chaining

## Pitfalls

- Increases code size (duplicated fields in builder and product)
- Overkill for simple objects with few parameters
- Mutable builder during construction, but immutable product at end — ensure `build()` creates a defensive copy if needed
