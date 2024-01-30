# Quick Example
## Input
```java
class MyClass {
    //
    @PersistField
    private final String id;
    // 
    @PersistField("array")
    private final String[] strings;



    @Constructor
    private MyClass(@Parameter String id, @Parameter("array") List<String> extra) {
        this.id = id;
        this.strings = extra == null ? {"Hello", ", ", "World", "!"} : extra.toArray(String[]::new);
    }
}
```

## Output
```yaml
id:
```
---