# Abstract Factory

Provides an interface for creating families of related or dependent objects without specifying their concrete classes.

## Example

```java
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class WinFactory implements GUIFactory {
    public Button createButton() { return new WinButton(); }
    public Checkbox createCheckbox() { return new WinCheckbox(); }
}

class MacFactory implements GUIFactory {
    public Button createButton() { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

interface Button { void paint(); }
interface Checkbox { void paint(); }

class Application {
    private Button button;
    private Checkbox checkbox;

    Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }
}
```

## Best Practices

- Use when products must be used together (compatibility constraint)
- Pass the factory via dependency injection rather than hard-coding
- Combine with Factory Method for individual product creation

## Pitfalls

- Adding a new product family is easy; adding a new product type requires changing all factories (violates OCP)
- Overkill for simple product creation needs
- Increases code complexity with many interfaces and classes
