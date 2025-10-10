### Annotation

```java

@Target({})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Error {
    String fileName() default "";

    String folder() default "";

    boolean versioned() default false;
}
```

### Examples

```java

@ExcelRepository(loggable = true)
public interface ToModelRepository {

    @ToModel(error = @Error(fileName = "validatedWithExcelError.xlsx", versioned = false))
    ExcelValidated<Employee> validatedWithExcelError(File file);

}
```

| ATTRIBUTE | TYPE    | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                      |
|-----------|---------|----------|---------------|------------------------------------------------------------------|
| fileName  | String  | NOT      |               | Name of the error file, including the extension                  |
| folder    | String  | NOT      |               | Error file path, by default it takes the system temporary folder |
| versioned | Boolean | NOT      | FALSE         | Adds a random versioning suffix                                  |

