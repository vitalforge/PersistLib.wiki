# Quick Example
## Input
```java
public class ExampleObject {
    @PersistField
    private String name;

    @PersistField("info/age")
    private int age;

    @Constructor
    public ExampleObject(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @PersistResult("name-and-age")
    public String getNameAndAge() {
        return name + " is " + age + " years old.";
    }
}
```

## Output
```yaml
name: ...
info:
  age: ...
name-and-age: ...
```
---