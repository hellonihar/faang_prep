# Chain of Responsibility

Passes a request along a chain of handlers. Each handler decides either to process the request or forward it to the next handler.

## Example

```java
abstract class Handler {
    protected Handler next;
    void setNext(Handler next) { this.next = next; }
    abstract void handle(String request);
}

class AuthHandler extends Handler {
    void handle(String request) {
        if (request.contains("auth")) System.out.println("Auth checked");
        else if (next != null) next.handle(request);
    }
}

class LoggingHandler extends Handler {
    void handle(String request) {
        System.out.println("Log: " + request);
        if (next != null) next.handle(request);
    }
}

class ValidationHandler extends Handler {
    void handle(String request) {
        if (request != null && !request.isEmpty()) {
            System.out.println("Valid");
            if (next != null) next.handle(request);
        }
    }
}

// Usage
Handler chain = new AuthHandler();
chain.setNext(new LoggingHandler());
chain.getNext().setNext(new ValidationHandler());
chain.handle("auth:hello");
```

## Best Practices

- Use when multiple handlers may process a request, and the order matters
- Use when the set of handlers should be configurable at runtime
- Consider breaking the chain if a handler must stop processing (early exit)

## Pitfalls

- No guarantee a request is handled (add a default "catch-all" handler if needed)
- Debugging is harder — flow is scattered across multiple handlers
- Can degrade performance if the chain is long
- Cyclic chains cause infinite loops
