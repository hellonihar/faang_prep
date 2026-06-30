# Interpreter

Defines a grammar for a language and provides an interpreter to evaluate sentences in that language. Used for simple domain-specific languages.

## Example

```java
interface Expression {
    int interpret();
}

class Number implements Expression {
    private int value;
    Number(int value) { this.value = value; }
    public int interpret() { return value; }
}

class Add implements Expression {
    private Expression left, right;
    Add(Expression left, Expression right) { this.left = left; this.right = right; }
    public int interpret() { return left.interpret() + right.interpret(); }
}

class Subtract implements Expression {
    private Expression left, right;
    Subtract(Expression left, Expression right) { this.left = left; this.right = right; }
    public int interpret() { return left.interpret() - right.interpret(); }
}

// Parser for "number number op"
class Parser {
    static Expression parse(String input) {
        String[] tokens = input.split(" ");
        Expression left = new Number(Integer.parseInt(tokens[0]));
        Expression right = new Number(Integer.parseInt(tokens[1]));
        return tokens[2].equals("+") ? new Add(left, right) : new Subtract(left, right);
    }
}

// Usage
Expression expr = Parser.parse("5 3 +");  // 5 + 3 = 8
System.out.println(expr.interpret());
```

## Best Practices

- Use for simple, frequently used DSLs (regex, math expressions, SQL filters)
- Combine with Composite pattern (expressions form a tree)
- Consider a parser library or ANTLR for anything beyond trivial grammars

## Pitfalls

- Complexity grows quickly with grammar size — not suitable for full programming languages
- Can become slow — each expression creates many objects (use Flyweight to mitigate)
- Maintenance burden if grammar evolves frequently
