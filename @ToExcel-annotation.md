```java
@ExcelRepository
public interface ToExcelRepository {

    @ToExcel   
    Path employeeReportWithAnnotationBeansAndStyles(List<Employee> employeeList);

    @ToExcel(versioned = true, prefix = "TIT-")
    Path titleReportWithAnnotationAndStyles(List<Title> employeeList);

    @ToExcel(interceptor = LogToExcelInterceptor.class)
    Path customerReportWithInterceptor(List<Customer> customerList);

    @ToExcel(mapper = SimpleToExcelMapper.class)
    Path customerReportWithMapper(List<Customer> customerList);
}
```

###### _Supports return values of type: View, Path or File extension_ ######

| ATTRIBUTE             | TYPE                           | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                                         |
|-----------------------|--------------------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| loggeable             | Boolean                        | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level                               |
| excelConfigurationBean | String | NOT | | Excel configuration bean name |
| path | String | NOT | | Path where the execution result is stored |
| fileName | String | NOT | | Name of the generated file |
| prefix | String | NOT | | Prefix of the generated file name |
| versioned | Boolean | NOT | FALSE | If enabled the resulting file name will have a random suffix |
| interceptor | ToExcelInterceptor | NOT | | Interceptor class, must be a handling bean | 
| mapper | ToExcelMapper | NOT | | Mapper class, must be a handling bean
