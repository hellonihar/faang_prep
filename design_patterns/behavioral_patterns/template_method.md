# Template Method

Defines the skeleton of an algorithm in a base class, letting subclasses override specific steps without changing the algorithm's structure.

## Example

```java
abstract class DataMiner {
    // Template method
    final void mine(String path) {
        openFile(path);
        extractData();
        parseData();
        analyze();
        closeFile();
        sendReport();
    }

    abstract void extractData();
    abstract void parseData();

    // Common steps with default implementations
    void openFile(String path) { System.out.println("Opening " + path); }
    void closeFile() { System.out.println("Closing file"); }

    // Hook — optional override
    void sendReport() { } // default: no report
    void analyze() { System.out.println("Analyzing"); }
}

class PDFDataMiner extends DataMiner {
    void extractData() { System.out.println("Extracting PDF data"); }
    void parseData() { System.out.println("Parsing PDF"); }
    @Override void sendReport() { System.out.println("Sending PDF report"); }
}

class CSVDataMiner extends DataMiner {
    void extractData() { System.out.println("Extracting CSV data"); }
    void parseData() { System.out.println("Parsing CSV"); }
}

// Usage
DataMiner pdfMiner = new PDFDataMiner();
pdfMiner.mine("report.pdf");

DataMiner csvMiner = new CSVDataMiner();
csvMiner.mine("data.csv");
```

## Best Practices

- Use when multiple classes share the same algorithm skeleton but differ in implementation details
- Mark the template method as `final` to prevent subclasses from changing the algorithm structure
- Use hooks (methods with empty default implementations) for optional steps
- Keep primitive operations (abstract steps) focused and few

## Pitfalls

- Can violate LSP if subclasses override steps in ways that change expected behavior
- Hard to debug — stack traces span base and subclass
- Leads to rigid class hierarchies — consider Strategy if you need to swap algorithms at runtime
