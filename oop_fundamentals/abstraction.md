# Abstraction

Abstraction is the principle of hiding complex implementation details and exposing only the essential features of an object. It reduces complexity and isolates the impact of change.

## Key Ideas

- **Hide complexity** — show only what's relevant to the caller
- **Reduce cognitive load** — caller works at a higher conceptual level
- **Decouple** — implementation can change without affecting callers

## Abstract Classes vs Interfaces (Java)

| Feature          | Abstract Class         | Interface                |
| ---------------- | ---------------------- | ------------------------ |
| Can have state   | Yes                    | No (static constants ok) |
| Method types     | Abstract + concrete    | Abstract (defaults ok)   |
| Multiple inherit | No                     | Yes                      |
| Constructors     | Yes                    | No                       |

## Example

```java
abstract class Database {
    abstract void connect(String url);
    abstract void disconnect();
    abstract ResultSet query(String sql);
}

class MySQLDatabase extends Database {
    void connect(String url) { /* MySQL-specific */ }
    void disconnect() { /* MySQL-specific */ }
    ResultSet query(String sql) { /* MySQL-specific */ }
}

// Client code depends only on the abstraction
Database db = new MySQLDatabase();
db.connect("jdbc:mysql://localhost:3306/mydb");
ResultSet rs = db.query("SELECT * FROM users");
```

The client does not need to know *how* MySQL connects or queries — only *that* it can.
