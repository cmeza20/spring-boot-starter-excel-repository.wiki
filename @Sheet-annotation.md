### Annotation
```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Repeatable(Sheets.class)
@Documented
public @interface Sheet {
    @AliasFor("value")
    String name() default "";

    @AliasFor("name")
    String value() default "";

    boolean autosize() default true;

    Header header() default @Header();

    Table table() default @Table();

    Mapping[] mappings() default {};
}
```
### Examples
```java
// IN MODELS
@Data
@Sheet(name = "Titles")
public class Title {

}

// IN REPOSITORIES
@ExcelRepository
public interface ToExcelRepository {

    @ToExcel
    @Sheet("customSheetConfiguration")    
    Path titleReportWithAnnotationAndStyles(List<Title> employeeList);

    @ToExcel
    @Sheet(name = "CUSTOMERS", mappings = {
            @Mapping(value = "customerId", headerName = "ID"),
            @Mapping(value = "customerName", headerName = "NAME"),
    })
    Path customerReportWithMappings(List<Customer> customerList);

    @ToExcel
    @Sheet("customerSheetConfiguration")
    @Sheet("customSheetConfiguration")
    Path customersAndEmployeesReport(List<Customer> customerList, List<Employee> employeeList);
   
}
```

| ATTRIBUTE | TYPE       | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                 |
|-----------|------------|----------|---------------|-------------------------------------------------------------|
| name      | String     | NOT      |               | Sheet name, equal to "value"                                |
| value     | String     | NOT      |               | Sheet name, equal to "name"                                 |
| autosize  | Boolean    | NOT      | TRUE          | Adjust column size to fit the contents of its rows          |
| header    | @Header    | YES      | @Header       | @Header configuration for that sheet                        |
| table     | @Table     | YES      | @Table        | @Table configuration for that sheet                         |
| mappings  | @Mapping[] | NO       |               | Specifies additional columns, using the @Mapping annotation |