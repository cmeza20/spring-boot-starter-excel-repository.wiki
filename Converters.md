### Converters

Manual use of the converter that uses internal repositories

##### ToExcelConverter Class #####

| METHOD                      | CLASS                  | DESCRIPTION                                                                                                   |
|-----------------------------|------------------------|---------------------------------------------------------------------------------------------------------------|
| toExcel()                   | ToExcelConverter    | Converter that generates an Excel from a list of models                                                       |
| toModel(Class<?>)           | ToModelConverter    | Converter that reads an Excel file and generates a list of models                                               |
| toModel(Class<?>, Class<?>) | ToModelMapConverter | Converter that reads an Excel file, generates a list of models and converts the result to another type of model |

### toExcel() :: Example

```java

import java.util.ArrayList;
private List<Person> personList = new ArrayList<>();

@Test
void toExcelConverterTest() {

    ToExcelConverter excel = Converter.toExcel();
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
@Test
void testModel() throws FileNotFoundException {
    ToModelConverter<Customer> converter = Converter.toModel(Customer.class);
    converter.withModelMapper(new CustomMapper());
    converter.withMapping("customerId", "ID")
            .withMapping("customerName", "NAME")
            .withMapping("customerCode", "CODE")
            .withMapping("address", "ADDRESS")
            .withMapping("employee.id", "EMP ID")
            .withMapping("employee.name", "EMP NAME")
            .withMapping("size", "SIZE")
            .withMapping("createdAt", "CREATED AT")
            .withMapping("modifiedAt", "MODIFIED AT")
            .withMapping("approbation", "APPROBATION")
            .withMapping("officeHours", "OFFICE HOURS");


    File file = ResourceUtils.getFile("classpath:customers.xlsx");

    List<Customer> results = converter.build(file);

    Assertions.assertNotNull(results, "Customers not found");
```

### toModel(Class<?>, Class<?>) :: Example

```java
@Test
void testModelMap() throws FileNotFoundException {
    ToModelMapConverter<Customer, SimpleCustomer> converter = Converter.toModel(Customer.class, SimpleCustomer.class);
    converter.withModelMapper(new CustomMapper());
    converter.withMapping("customerId", "ID")
            .withMapping("customerName", "NAME")
            .withMapping("customerCode", "CODE")
            .withMapping("address", "ADDRESS")
            .withMapping("employee.id", "EMP ID")
            .withMapping("employee.name", "EMP NAME")
            .withMapping("size", "SIZE")
            .withMapping("createdAt", "CREATED AT")
            .withMapping("modifiedAt", "MODIFIED AT")
            .withMapping("approbation", "APPROBATION")
            .withMapping("officeHours", "OFFICE HOURS");

    converter.withMapModel((pos, customer) ->
            new SimpleCustomer()
                    .setId(customer.getCustomerId())
                    .setName(customer.getCustomerName())
                    .setCode(customer.getCustomerCode())
                    .setAddress(customer.getAddress())
                    .setApprobation(customer.getApprobation()));

    File file = ResourceUtils.getFile("classpath:customers.xlsx");

    List<SimpleCustomer> simpleCustomers = converter.buildMap(file);

    Assertions.assertNotNull(simpleCustomers, "Customers not found");
}
```