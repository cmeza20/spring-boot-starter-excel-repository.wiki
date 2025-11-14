```java
@ExcelRepository
public interface CustomerRepository {
    // Methods
}
```

| ATTRIBUTE                  | TYPE    | REQUIRED | DEFAULT VALUE          | DESCRIPTION                                                      |
|----------------------------|---------|----------|------------------------|------------------------------------------------------------------|
| loggeable                  | Boolean | NOT      | FALSE                  | Print information about the method and its result to the console |
| dslName | String | NOT | '' | Custom name that replaces the class name when using the DSL configuration |
