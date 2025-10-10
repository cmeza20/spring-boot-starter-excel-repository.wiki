### Annotation
```java
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Column {
    @AliasFor("header")
    String value() default "";

    @AliasFor("value")
    String header() default "";

    String mapping() default "";

    boolean ignored() default false;

    String styleName() default "";

    int[] styleRow() default {};
}
```
### Example
```java
@Data
public class Employee {    
    @Column("identification")
    private Long id;

    @Column(ignored = true)
    private String name;

    @Column(value = "last_name", styleName = "CUSTOM_COLUMN_STYLE")
    private String lastName;

    @Column(mapping = "title.name", header = "title_name")
    private Title title;
}
```

| ATTRIBUTE | TYPE      | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                            |
|-----------|-----------|----------|---------------|--------------------------------------------------------------------------------------------------------|
| value     | String    | NOT      |               | Header name, equal to "header"                                                                         |
| header    | String    | NOT      |               | Header name, equal to "value"                                                                          |
| mapping   | String    | NOT      |               | Object attribute mapping                                                                               |
| ignored   | Boolean   | NOT      | false         | Specifies that this attribute is ignored on read/write                                                 |
| styleName | String    | NOT      |               | Name of the specific style within the commit or @Style annotation, only available to generate an Excel |
| styleRow  | Integer[] | NOT      |               | Cell number that will apply the style, only available to generate an Excel                             |
