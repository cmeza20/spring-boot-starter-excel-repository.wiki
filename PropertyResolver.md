### PropertyResolver

Interface that provides a service to resolve keys from the properties

```java
public interface ExcelPropertyResolver {
    String resolvePlaceholders(String key);

    String resolveRequiredPlaceholders(String key);
}
```

| METHOD                        | CLASS  | DESCRIPTION                                                                       |
|-------------------------------|--------|-----------------------------------------------------------------------------------|
| resolvePlaceholders()         | String | Returns the value of the key                                                      |
| resolveRequiredPlaceholders() | String | Returns the value of the key, but it must exist, otherwise it throws an Exception |

### Example

```java

@Component
public class TestClass implements ExcelRepositoryAware {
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
        String key = "${platform.origin.name}";
        String value = propertiesResolver.resolvePlaceholders(key);

        Assertions.assertEquals("C0001", value, key + " not found");
    }
}
```
