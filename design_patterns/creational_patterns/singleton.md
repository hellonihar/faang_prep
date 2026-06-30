# Singleton

Ensures a class has only one instance and provides a global point of access to it.

## Example

```java
public class DatabaseConnection {
    private static volatile DatabaseConnection instance;
    private DatabaseConnection() { }

    public static DatabaseConnection getInstance() {
        if (instance == null) {
            synchronized (DatabaseConnection.class) {
                if (instance == null) {
                    instance = new DatabaseConnection();
                }
            }
        }
        return instance;
    }
}
```

## Best Practices

- Use double-checked locking with `volatile` for thread safety (Java)
- Consider enum-based singleton (`enum Database { INSTANCE }`) — simplest, serialization-safe
- Lazy initialization only if the instance is expensive and not always needed

## Pitfalls

- Violates SRP (manages own lifecycle + business logic)
- Hard to unit test (global state, cannot mock easily)
- Hidden dependencies — callers couple to concrete class
- Not thread-safe by default in naive implementations
- Can become a bottleneck in concurrent systems
