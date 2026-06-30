# Mediator

Reduces chaotic dependencies between objects by restricting direct communication. Objects communicate only through a mediator, promoting loose coupling.

## Example

```java
interface Mediator {
    void notify(Component sender, String event);
}

class Dialog implements Mediator {
    private Button button;
    private TextBox textBox;
    private CheckBox checkBox;

    void setButton(Button b) { this.button = b; }
    void setTextBox(TextBox t) { this.textBox = t; }
    void setCheckBox(CheckBox c) { this.checkBox = c; }

    public void notify(Component sender, String event) {
        if (sender == checkBox && event.equals("check")) {
            textBox.setEnabled(checkBox.isChecked());
        }
        if (sender == button && event.equals("click")) {
            System.out.println("Submitting: " + textBox.getText());
        }
    }
}

class Component {
    protected Mediator mediator;
    Component(Mediator m) { this.mediator = m; }
}

class Button extends Component {
    Button(Mediator m) { super(m); }
    void click() { mediator.notify(this, "click"); }
}

class TextBox extends Component {
    private String text;
    private boolean enabled = true;
    TextBox(Mediator m) { super(m); }
    void setEnabled(boolean e) { this.enabled = e; }
    boolean isChecked() { return enabled; }
    String getText() { return text; }
}

class CheckBox extends Component {
    private boolean checked;
    CheckBox(Mediator m) { super(m); }
    boolean isChecked() { return checked; }
    void toggle() { checked = !checked; mediator.notify(this, "check"); }
}
```

## Best Practices

- Use when many objects communicate in complex, hard-to-maintain ways
- A mediator can be reused across similar workflows
- Consider event buses or message queues as modern mediator implementations

## Pitfalls

- The mediator can become a god object (monolithic and coupled to everything)
- Overkill if communication is simple and components are few
- Adds indirection — harder to trace the flow of a request
