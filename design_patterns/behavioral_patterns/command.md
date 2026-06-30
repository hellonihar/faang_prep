# Command

Encapsulates a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

## Example

```java
// Command interface
interface Command {
    void execute();
    void undo();
}

// Receiver
class Light {
    void on() { System.out.println("Light ON"); }
    void off() { System.out.println("Light OFF"); }
}

// Concrete commands
class LightOnCommand implements Command {
    private Light light;
    LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.on(); }
    public void undo() { light.off(); }
}

class LightOffCommand implements Command {
    private Light light;
    LightOffCommand(Light light) { this.light = light; }
    public void execute() { light.off(); }
    public void undo() { light.on(); }
}

// Invoker
class RemoteControl {
    private Command slot;

    void setCommand(Command cmd) { this.slot = cmd; }
    void pressButton() { slot.execute(); }
    void pressUndo() { slot.undo(); }
}

// Usage
Light light = new Light();
RemoteControl remote = new RemoteControl();

remote.setCommand(new LightOnCommand(light));
remote.pressButton(); // Light ON
remote.pressUndo();   // Light OFF
```

## Best Practices

- Support undo by storing the previous command or adding an `undo()` method
- Composite commands (macro) to execute multiple commands in sequence
- Useful for job queues, transaction logging, and GUI action mapping
- Keep commands small — each should encapsulate one action

## Pitfalls

- Proliferation of small command classes for every action
- Commands may duplicate receiver interface methods
- Undo stack can grow unbounded — limit its size
