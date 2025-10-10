### Annotation

```java

@Target({})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Mapping {
    String value();

    String headerName() default "";

    String styleAliasBean() default "";
}
```

### Example

```java

@ExcelRepository
public interface ToModelRepository {

    @ToModel(mappings = {
            @Mapping(value = "customerId", headerName = "ID"),
            @Mapping(value = "customerName", headerName = "NAME"),
            @Mapping(value = "customerCode", headerName = "CODE"),
            @Mapping(value = "address", headerName = "ADDRESS"),
            @Mapping(value = "employee.id", headerName = "EMP ID"),
            @Mapping(value = "employee.name", headerName = "EMP NAME"),
            @Mapping(value = "size", headerName = "SIZE"),
            @Mapping(value = "createdAt", headerName = "CREATED AT"),
            @Mapping(value = "modifiedAt", headerName = "MODIFIED AT"),
            @Mapping(value = "approbation", headerName = "APPROBATION"),
            @Mapping(value = "officeHours", headerName = "OFFICE HOURS"),
    })
    MapValidated<Customer, SimpleCustomer> validatedWithMapTransform(File file);
}
```

| ATTRIBUTE      | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                              |
|----------------|--------|----------|---------------|------------------------------------------|
| value          | String | YES      |               | Bean attribute                           |
| headerName     | String | NOT      |               | Header name in Excel                     |
| styleAliasBean | String | NOT      |               | Name of the bean that contains the style |
