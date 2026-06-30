# Bridge

Decouples an abstraction from its implementation so that the two can vary independently.

## Example

```java
// Implementation hierarchy
interface Device {
    void turnOn();
    void turnOff();
    void setVolume(int percent);
}

class TV implements Device {
    public void turnOn() { /* TV on */ }
    public void turnOff() { /* TV off */ }
    public void setVolume(int p) { /* TV volume */ }
}

class Radio implements Device {
    public void turnOn() { /* Radio on */ }
    public void turnOff() { /* Radio off */ }
    public void setVolume(int p) { /* Radio volume */ }
}

// Abstraction hierarchy
abstract class Remote {
    protected Device device;
    Remote(Device device) { this.device = device; }
    abstract void togglePower();
    abstract void volumeUp();
}

class BasicRemote extends Remote {
    BasicRemote(Device d) { super(d); }
    void togglePower() { /* uses device.turnOn/turnOff */ }
    void volumeUp() { device.setVolume(device.getVolume() + 10); }
}

class AdvancedRemote extends Remote {
    AdvancedRemote(Device d) { super(d); }
    void mute() { device.setVolume(0); }
}
```

## Best Practices

- Use when both abstraction and implementation may vary independently
- Use when a change in implementation should not affect clients
- Prevents class explosion (n² classes → n+m with Bridge)

## Pitfalls

- Adds complexity; not useful if only one implementation exists
- Requires upfront design — hard to retrofit
- Clients must know about both abstraction and implementation layers
