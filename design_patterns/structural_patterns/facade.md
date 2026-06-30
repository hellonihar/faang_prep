# Facade

Provides a simplified, unified interface to a complex subsystem. Hides the complexity of the subsystem from the client.

## Example

```java
// Complex subsystem classes
class CPU {
    void freeze() { /* ... */ }
    void jump(long position) { /* ... */ }
    void execute() { /* ... */ }
}

class Memory {
    void load(long position, byte[] data) { /* ... */ }
}

class HardDrive {
    byte[] read(long lba, int size) { return new byte[0]; }
}

// Facade
class ComputerFacade {
    private CPU cpu = new CPU();
    private Memory memory = new Memory();
    private HardDrive hd = new HardDrive();

    public void start() {
        cpu.freeze();
        memory.load(0, hd.read(0, 1024));
        cpu.jump(0);
        cpu.execute();
    }
}

// Client — one call instead of managing the entire subsystem
class Client {
    public static void main(String[] args) {
        ComputerFacade computer = new ComputerFacade();
        computer.start();
    }
}
```

## Best Practices

- Use to provide a simple entry point to a complex library or framework
- Can offer multiple facades for different client needs
- The facade does not hide the subsystem — advanced clients can still access it directly

## Pitfalls

- Can become a god object if it grows too large
- Adds a layer — may be unnecessary if the subsystem is already simple
- Clients become coupled to the facade; changing the facade affects all clients
