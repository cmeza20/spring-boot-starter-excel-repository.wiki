### Aware

Interface to obtain certain Beans managed by the library

```java
public interface ExcelRepositoryAware extends Aware {
    default String getQualifier() {
        return "excelRepositoryTemplate";
    }

    void setExcelRepositoryTemplate(ExcelRepositoryTemplate excelRepositoryTemplate);

    void setPropertiesResolver(ExcelPropertyResolver propertiesResolver);
}
```


| METHOD                      | CLASS  | DESCRIPTION                                                                      |
|-----------------------------|--------|----------------------------------------------------------------------------------|
| getQualifier()                   | String | Name of the managed bean                                                  |
| setExcelRepositoryTemplate()           | Void   | ExcelRepositoryTemplate bean object comes as a parameter.                                                  |
| setPropertiesResolver() | Void   | The ExcelPropertyResolver bean object comes as a parameter. |

### Example

```java
@Component
public class MyCustomAware implements ExcelRepositoryAware {
    @override
    public String getQualifier() {
        return super.getQualifier();
    }

    @override
    public void setExcelRepositoryTemplate(ExcelRepositoryTemplate excelRepositoryTemplate) {
        //Business logic
    }

    @override
    public void setPropertiesResolver(ExcelPropertyResolver propertiesResolver) {
        //Business logic
    }
}
```
