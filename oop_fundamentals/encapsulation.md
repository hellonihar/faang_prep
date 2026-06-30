# Encapsulation

Encapsulation is the bundling of data (fields) and methods (functions) that operate on that data into a single unit (class), while restricting direct access to some of the object's internal state.

## Key Ideas

- **Data hiding** — internal state is kept private; access is controlled via public methods
- **Controlled access** — getters/setters or business methods enforce invariants
- **Flexibility** — internal implementation can change without affecting external code

## Example

```java
class BankAccount {
    private double balance;

    public BankAccount(double initial) {
        if (initial < 0) throw new IllegalArgumentException();
        this.balance = initial;
    }

    public double getBalance() { return balance; }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException();
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount <= 0 || amount > balance) throw new IllegalArgumentException();
        balance -= amount;
    }
}
```

## Benefits

- Protects object integrity (invalid states are prevented)
- Reduces coupling (callers rely on interface, not internals)
- Easier to maintain and refactor
