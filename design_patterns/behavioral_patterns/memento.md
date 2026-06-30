# Memento

Captures and externalizes an object's internal state so that the object can be restored to this state later, without violating encapsulation.

## Example

```java
// Memento
class EditorState {
    private final String content;
    private final int cursorPosition;

    EditorState(String content, int cursorPosition) {
        this.content = content;
        this.cursorPosition = cursorPosition;
    }

    String getContent() { return content; }
    int getCursorPosition() { return cursorPosition; }
}

// Originator
class Editor {
    private String content;
    private int cursorPosition;

    void write(String text) { this.content = text; }
    void setCursor(int pos) { this.cursorPosition = pos; }

    EditorState save() {
        return new EditorState(content, cursorPosition);
    }

    void restore(EditorState state) {
        this.content = state.getContent();
        this.cursorPosition = state.getCursorPosition();
    }
}

// Caretaker
class History {
    private Stack<EditorState> states = new Stack<>();

    void push(EditorState state) { states.push(state); }

    EditorState pop() {
        return states.isEmpty() ? null : states.pop();
    }
}

// Usage
Editor editor = new Editor();
History history = new History();

editor.write("Hello");
history.push(editor.save());

editor.write("Hello World");
editor.setCursor(11);
history.push(editor.save());

editor.write("Hello World!");
history.push(editor.save());

editor.restore(history.pop()); // undo last
editor.restore(history.pop()); // undo again
```

## Best Practices

- Use for undo/redo functionality
- Mementos should be immutable to guarantee state integrity
- Manage memento lifecycle via a caretaker (not the originator)

## Pitfalls

- Can consume significant memory if states are large (consider incremental snapshots)
- Originator may expose too much internal state if memento is not opaque
- Caretaker must clean up mementos to avoid memory leaks
- Not suitable for real-time systems with strict performance constraints
