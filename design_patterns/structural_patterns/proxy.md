# Proxy

Provides a surrogate or placeholder for another object to control access to it. Common types: virtual, protection, remote, logging, caching.

## Example

```java
interface Image {
    void display();
}

class RealImage implements Image {
    private String filename;

    RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading " + filename);
    }

    public void display() { System.out.println("Displaying " + filename); }
}

class ProxyImage implements Image {
    private RealImage realImage;
    private String filename;

    ProxyImage(String filename) { this.filename = filename; }

    public void display() {
        if (realImage == null) realImage = new RealImage(filename);
        realImage.display();
    }
}

// Usage — lazy loading
Image image = new ProxyImage("photo.jpg");
// Image is NOT loaded here — only when display() is called
image.display();
```

## Best Practices

- Virtual proxy for lazy loading (expensive objects)
- Protection proxy to control access based on permissions
- Logging proxy for audit trails
- Remote proxy for local representatives of remote objects
- Keep the proxy interface identical to the real subject

## Pitfalls

- Adds indirection — may introduce latency if not needed
- Can complicate debugging (calls go through proxy)
- If the proxy and real subject have different lifecycles, memory management is trickier
- Overuse leads to unnecessary abstraction
