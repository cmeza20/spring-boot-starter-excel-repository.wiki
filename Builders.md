### ExcelRepositoryTemplate

Manual execution to convert a model to Excel and an Excel to a model

| METHOD                      | CLASS                  | DESCRIPTION                                                                                                   |
|-----------------------------|------------------------|---------------------------------------------------------------------------------------------------------------|
| toExcel()                   | ModelToExcelBuilder    | Builder that generates an Excel from a list of models                                                         |
| toModel(Class<?>)           | ExcelToModelBuilder    | Builder that reads an Excel file and generates a list of models                                               |
| toModel(Class<?>, Class<?>) | ExcelToModelMapBuilder | Builder that reads an Excel file, generates a list of models and converts the result to another type of model |

### toExcel() :: Example

```java

import java.util.ArrayList;

@Autowired
private ExcelRepositoryTemplate excelRepositoryTemplate;
private List<Person> personList = new ArrayList<>();

@Test
void toExcelRepositoryTest() {

    ModelToExcelBuilder excel = excelRepositoryTemplate.toExcel();
    excel.withKey("ManualRepositoryTest::toExcelRepositoryWithoutAnnotationsTest");
    excel.sheet()
            .withHeader(excelHeaderConverter -> {
                excelHeaderConverter.setHeader(true);
                excelHeaderConverter.setHeightMultiplier(2);
            })
            .withSheetName(sheetName)
            .withData(personList);

    Path result = excel.buildFile();
    Assertions.assertNotNull(result, String.format("Excel path not found: %s", result));
}
```


### toModel(Class<?>) :: Example

```java
@Autowired
private ExcelRepositoryTemplate excelRepositoryTemplate;

@Test
void test() throws FileNotFoundException {
    ExcelToModelBuilder<Customer> builder = excelRepositoryTemplate.toModel(Customer.class);
    builder.withMapping("customerId", "ID")
            .withMapping("customerName", "NAME")
            .withMapping("customerCode", "CODE")
            .withMapping("address", "ADDRESS")
            .withMapping("employee.id", "EMP ID")
            .withMapping("employee.name", "EMP NAME")
            .withMapping("size", "SIZE")
            .withMapping("createdAt", "CREATED AT")
            .withMapping("modifiedAt", "MODIFIED AT")
            .withMapping("approbation", "APPROBATION")
            .withMapping("officeHours", "OFFICE HOURS")
            .loggable(true)
            .withModelConfiguration(con -> {
                con.setHierarchical(true);
            });

    File file = ResourceUtils.getFile("classpath:customers.xlsx");

    List<Customer> customers = builder.build(file);

    Assertions.assertNotNull(customers, "Customers not found");
}
```

### toModel(Class<?>, Class<?>) :: Example

```java
@Autowired
private ExcelRepositoryTemplate excelRepositoryTemplate;

@Test
void testMap() throws FileNotFoundException {
    ExcelToModelMapBuilder<Customer, SimpleCustomer> builder = excelRepositoryTemplate.toModel(Customer.class, SimpleCustomer.class);
    builder.withMapping("customerId", "ID")
            .withMapping("customerName", "NAME")
            .withMapping("customerCode", "CODE")
            .withMapping("address", "ADDRESS")
            .withMapping("employee.id", "EMP ID")
            .withMapping("employee.name", "EMP NAME")
            .withMapping("size", "SIZE")
            .withMapping("createdAt", "CREATED AT")
            .withMapping("modifiedAt", "MODIFIED AT")
            .withMapping("approbation", "APPROBATION")
            .withMapping("officeHours", "OFFICE HOURS")
            .loggable(true)
            .withModelConfiguration(con -> {
                con.setHierarchical(true);
            });

    builder.withMapModel((pos, customer) ->
            new SimpleCustomer()
                    .setId(customer.getCustomerId())
                    .setName(customer.getCustomerName())
                    .setCode(customer.getCustomerCode())
                    .setAddress(customer.getAddress())
                    .setApprobation(customer.getApprobation()));

    File file = ResourceUtils.getFile("classpath:customers.xlsx");

    List<SimpleCustomer> customers = builder.buildMap(file);

    Assertions.assertNotNull(customers, "Customers not found");
}
```