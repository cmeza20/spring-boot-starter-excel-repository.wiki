```java
@ExcelRepository(loggable = true)
public interface ToModelRepository {

    @ToModel(mappings = @Mapping(value = "title.id", headerName = "title_id"))
    List<Employee> readEmployees(File file);

    @ToModel(mappings = @Mapping(value = "title.id", headerName = "title_id"), mapper = EmployeeToModelMapper.class)
    Validated<Employee> validatedEmployeesWithModelMapper(File file);

    @ToModel(mappings = @Mapping(value = "title.id", headerName = "title_id"), mapper = EmployeeToModelMapper.class)
    ValidatedError<Employee> validatedErrorEmployeesWithModelMapper(File file);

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
    }, mapper = CustomerToModelMapper.class, map = CustomerMapModel.class)
    MapValidated<Customer, SimpleCustomer> validatedWithMapTransform(File file);


    @ToModel(mappings = @Mapping(value = "title.id", headerName = "title_id"),
            mapper = EmployeeToModelMapper.class,
            error = @Error(fileName = "validatedWithExcelError.xlsx", versioned = false))
    ExcelValidated<Employee> validatedWithExcelError(File file);


    @ToModel
    ExcelValidated<Employee> validatedWithExcelErrorDsl(File file);
}
```

| ATTRIBUTE             | TYPE                           | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                                         |
|-----------------------|--------------------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| loggeable             | Boolean                        | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level                               |
| modelConfigurationBean| String | NOT | | Model configuration bean name |
| hierarchical | Boolean | NOT | true | | Analyzes attributes of type Object |
| sheetIndex | Integer | NOT | 0 | Indicate which sheet position should be read, starting from 0 |
| sheetName | String | NOT | | Indicate the sheet name should be read |
| rowCacheSize | Integer | NOT | 10 | Sets a number of rows in memory to read | 
| bufferSize | Integer | NOT | 1024 | Sets the size of the memory to be used | 
| mapper | ToModelMapper | NOT | | Specifies a mapping class, must be a managing bean | 
| map | MapModel | NOT | | Specifies a class parser, must be a managed bean | 
| mappings | Mapping[] | NOT | [] | Indicates custom mappings, @Mapping annotation |
| error | Error | NOT | | Sets settings for an error result, @Error annotation |

#### Supports return values of type: #### 
- List, 
- Set, 
- Stream, 
- ExcelValidated, 
- MapExcelValidated, 
- MapValidated, 
- MapViewValidated, 
- Validated, 
- ValidatedError, 
- ViewValidated 

#### Custom result types ####

###### _Validated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |

###### _ValidatedError:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| errors | List | List of all incorrect records, after validation |

###### _ViewValidated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |
| viewError | View | Error file (excel) of type View, after validation |

###### _ExcelValidated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |
| fileError | File | Error file (excel) of type File, after validation |

###### _MapExcelValidated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |
| fileError | File | Error file (excel) of type File, after validation |
| mapList | List | Returns a list of converted objects |

###### _MapValidated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |
| mapList | List | Returns a list of converted objects |

###### _MapViewValidated:_ ######
| ATTRIBUTE              | TYPE | DESCRIPTION |
|------------------------|------|-------------|
| all | List | List of all records read |
| successful | List | List of all correct records, after validation |
| errors | List | List of all incorrect records, after validation |
| viewError | View | Error file (excel) of type View, after validation |
| mapList | List | Returns a list of converted objects |