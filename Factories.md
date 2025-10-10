### Factories

Manual use of the Excel factory | model used in Converters

##### Factory Class #####

| METHOD                      | CLASS                 | DESCRIPTION                                                                      |
|-----------------------------|-----------------------|----------------------------------------------------------------------------------|
| getWorkbookFactory()                   | WorkbookFactory       | Factory that generates an Excel                                                  |
| getModelFactory(Class<?>)           | ModelFactory<?>       | Factory that generates an Model                                                  |
| getModelFactory(Class<?>, Class<?>) | ModelMapFactory<?, ?> | Factory that generates an Model and converts the result to another type of model |

### getWorkbookFactory() :: Example

```java
@Test
void testWorkbookFactory() {
    //Vars
    final String sheetName = "Mi Sheet 1";

    //Workbook
    WorkbookFactory workbookFactory = Factory.getWorkbookFactory();

    //Sheet
    workbookFactory.withSheet(sheet -> sheet.withName(sheetName));

    //Build validate
    SXSSFWorkbook workbook = workbookFactory.build();
    Assertions.assertNotNull(workbook, "SXSSFWorkbook is null");
}
```


### getModelFactory(Class<?>) :: Example

```java
@Test
void testModelFactory() {
    ModelFactory<Customer> customerModelFactory = Factory.getModelFactory(Customer.class);
    customerModelFactory.withHierarchical(true);
    customerModelFactory.withModelMapper(new CustomCustomerMapper());
    customerModelFactory.item()
            .withValue("customerId", 1L)
            .withValue("customerName", "Carlos")
            .withValue("customerCode", "C0001")
            .withValue("address", "Ca Santa Rosa 5686")
            .withValue("employee.title.id", "99")
            .withValue("employee.title.name", "Admin");

    customerModelFactory.item()
            .withValue("customerId", "2", Long.class)
            .withValue("customerName", "Luis")
            .withValue("customerCode", "C0002", String.class)
            .withValue("address", "Ca Santiago 686", String.class)
            .withValue("employee.title.id", "98")
            .withValue("employee.title.name", "Reporter");

    List<Customer> customers = customerModelFactory.build();

    Assertions.assertNotNull(customers, "Customers not found");
}
```

### getModelFactory(Class<?>, Class<?>) :: Example

```java
@Test
void testModelFactory() {
    ModelMapFactory<Customer, SimpleCustomer> customerModelFactory = Factory.getModelFactory(Customer.class, SimpleCustomer.class);
    customerModelFactory.withHierarchical(true);
    customerModelFactory.withModelMapper(new CustomCustomerMapper());
    customerModelFactory.item()
            .withValue("customerId", 1L)
            .withValue("customerName", "Carlos")
            .withValue("customerCode", "C0001")
            .withValue("address", "Ca Santa Rosa 5686")
            .withValue("employee.title.id", "99")
            .withValue("employee.title.name", "Admin");

    customerModelFactory.item()
            .withValue("customerId", "2", Long.class)
            .withValue("customerName", "Luis")
            .withValue("customerCode", "C0002", String.class)
            .withValue("address", "Ca Santiago 686", String.class)
            .withValue("employee.title.id", "98")
            .withValue("employee.title.name", "Reporter");

    customerModelFactory.withMapModel((pos, customer) ->
            new SimpleCustomer()
                    .setId(customer.getCustomerId())
                    .setName(customer.getCustomerName())
                    .setCode(customer.getCustomerCode())
                    .setAddress(customer.getAddress())
                    .setApprobation(customer.getApprobation())
                    .setEmployeeName(customer.getEmployee().getName()));

    List<SimpleCustomer> customers = customerModelFactory.buildMap();

    Assertions.assertNotNull(customers, "Customers not found");

}
```