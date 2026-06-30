# State

Allows an object to alter its behavior when its internal state changes. The object will appear to change its class.

## Example

```java
interface State {
    void pressPlay(Player player);
    void pressPause(Player player);
}

class PlayingState implements State {
    public void pressPlay(Player player) {
        System.out.println("Already playing");
    }
    public void pressPause(Player player) {
        System.out.println("Pausing");
        player.setState(new PausedState());
    }
}

class PausedState implements State {
    public void pressPlay(Player player) {
        System.out.println("Resuming");
        player.setState(new PlayingState());
    }
    public void pressPause(Player p) {
        System.out.println("Already paused");
    }
}

class StoppedState implements State {
    public void pressPlay(Player player) {
        System.out.println("Starting");
        player.setState(new PlayingState());
    }
    public void pressPause(Player p) {
        System.out.println("Cannot pause — stopped");
    }
}

class Player {
    private State state = new StoppedState();

    void setState(State s) { this.state = s; }

    void play() { state.pressPlay(this); }
    void pause() { state.pressPause(this); }
}

// Usage
Player player = new Player();
player.play();  // Starting
player.play();  // Already playing
player.pause(); // Pausing
player.pause(); // Already paused
player.play();  // Resuming
```

## Best Practices

- Use when an object's behavior depends on its state and it must change at runtime
- State objects are often stateless — make them singletons or reuse instances
- Define state transitions clearly — each state knows what states it can transition to
- Consider a finite state machine library for complex state machines

## Pitfalls

- Many state classes if there are many states — manageable if transitions are simple
- States that depend on each other's internal details create tight coupling
- Sharing state across contexts (if state is not purely behavioral) adds complexity
