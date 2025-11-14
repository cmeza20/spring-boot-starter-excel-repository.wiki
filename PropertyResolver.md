### PropertyResolver

Interface that provides a service to resolve keys from the properties

```java
public interface ExcelPropertyResolver {
    String resolvePlaceholders(String key);

    String resolvePlaceholders(String key, String message);

    String resolveRequiredPlaceholders(String key);

     String resolveRequiredPlaceholders(String key, String message);
}
```

| METHOD                        | CLASS  | DESCRIPTION                                                                       |
|-------------------------------|--------|-----------------------------------------------------------------------------------|
| resolvePlaceholders(String)         | String | Returns the value of the key                                                      |
| resolvePlaceholders(String, String)         | String | Returns the value of the key with custom message |
| resolveRequiredPlaceholders(String) | String | Returns the value of the key, but it must exist, otherwise it throws an Exception |
| resolveRequiredPlaceholders(String, String) | String | Returns the value of the key, but it must exist, otherwise it throws an Exception with custom message |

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
