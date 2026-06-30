# Adapter

Allows objects with incompatible interfaces to collaborate. Wraps an existing class with a new interface.

## Example

```java
// Target interface the client expects
interface MediaPlayer {
    void play(String filename);
}

// Adaptee — existing class with different interface
class AdvancedMediaPlayer {
    void playMp4(String filename) { /* ... */ }
    void playVlc(String filename) { /* ... */ }
}

// Adapter
class MediaAdapter implements MediaPlayer {
    private AdvancedMediaPlayer advanced = new AdvancedMediaPlayer();

    public void play(String filename) {
        if (filename.endsWith(".mp4")) advanced.playMp4(filename);
        else if (filename.endsWith(".vlc")) advanced.playVlc(filename);
    }
}

// Client
class AudioPlayer implements MediaPlayer {
    private MediaAdapter adapter = new MediaAdapter();

    public void play(String filename) {
        if (filename.endsWith(".mp3")) System.out.println("Playing mp3");
        else adapter.play(filename);
    }
}
```

## Best Practices

- Use when integrating with legacy or third-party code
- Consider two variants: class adapter (inheritance) and object adapter (composition) — prefer composition
- Clearly separate the adapter from business logic

## Pitfalls

- Adds indirection; don't overuse for trivial interface differences
- Can accumulate adapters if the system grows without refactoring the source
- Class adapter (multiple inheritance) not available in Java/C# — use object adapter instead
