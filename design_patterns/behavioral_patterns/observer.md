# Observer

Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

## Example

```java
interface Observer {
    void update(float temperature);
}

interface Subject {
    void attach(Observer o);
    void detach(Observer o);
    void notifyObservers();
}

class WeatherStation implements Subject {
    private List<Observer> observers = new ArrayList<>();
    private float temperature;

    void setTemperature(float t) {
        this.temperature = t;
        notifyObservers();
    }

    public void attach(Observer o) { observers.add(o); }
    public void detach(Observer o) { observers.remove(o); }
    public void notifyObservers() {
        for (var o : observers) o.update(temperature);
    }
}

class PhoneDisplay implements Observer {
    public void update(float temp) {
        System.out.println("Phone: temp is " + temp);
    }
}

class WindowDisplay implements Observer {
    public void update(float temp) {
        System.out.println("Window: temp is " + temp);
    }
}

// Usage
WeatherStation station = new WeatherStation();
station.attach(new PhoneDisplay());
station.attach(new WindowDisplay());
station.setTemperature(25.5f);
// Both displays update automatically
```

## Best Practices

- Use when changes to one object require changes to others, and you don't know how many
- Push model (send data) vs pull model (observers fetch data) — pull is more flexible
- Consider weak references to prevent memory leaks (observers holding strong refs to subjects)
- Java has built-in `Observable`/`Observer` (deprecated) — use `PropertyChangeListener` or reactive streams

## Pitfalls

- Observers are notified in no particular order
- If an observer update triggers another subject change, you can get cascading updates or infinite loops
- Memory leaks if observers are not properly detached
- Too many notifications if state changes rapidly — batch or throttle updates
