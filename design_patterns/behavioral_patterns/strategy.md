# Strategy

Defines a family of interchangeable algorithms, encapsulates each one, and makes them interchangeable. Lets the algorithm vary independently from clients that use it.

## Example

```java
interface PaymentStrategy {
    void pay(double amount);
}

class CreditCardPayment implements PaymentStrategy {
    private String cardNumber;
    CreditCardPayment(String cardNumber) { this.cardNumber = cardNumber; }
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " via Credit Card");
    }
}

class PayPalPayment implements PaymentStrategy {
    private String email;
    PayPalPayment(String email) { this.email = email; }
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " via PayPal");
    }
}

class CryptoPayment implements PaymentStrategy {
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " via Crypto");
    }
}

class ShoppingCart {
    private List<Item> items = new ArrayList<>();

    void checkout(PaymentStrategy strategy) {
        double total = items.stream().mapToDouble(Item::getPrice).sum();
        strategy.pay(total);
    }
}

// Usage
ShoppingCart cart = new ShoppingCart();
// ... add items
cart.checkout(new CreditCardPayment("1234-5678"));
// Later, switch strategy
cart.checkout(new PayPalPayment("user@example.com"));
```

## Best Practices

- Use when you have multiple related algorithms differing only in behavior
- Use when a class has large conditional statements switching between variants
- Prefer strategy over inheritance when algorithms are independent of context state
- Strategies can be passed as constructor args, setters, or method params

## Pitfalls

- Clients must be aware of different strategies to choose the right one
- Overkill for simple, rarely-changing algorithms
- Increases object count (one class per strategy)
