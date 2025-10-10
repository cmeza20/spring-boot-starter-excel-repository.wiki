### Annotation

```java

@Target({})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Header {
    boolean header() default true;

    boolean freeze() default false;

    String styleName() default "";

    int headerHeightMultiplier() default -1;
}
```

| ATTRIBUTE              | TYPE    | REQUIRED | DEFAULT VALUE | DESCRIPTION                                    |
|------------------------|---------|----------|---------------|------------------------------------------------|
| header                 | Boolean | NOT      | TRUE          | Sets that the sheet will have a table          |
| freeze                 | Boolean | NOT      | FALSE         | Sets the table header to be frozen             |
| styleName              | String  | NOT      |               | Specifies the name of the style for the header |
| headerHeightMultiplier | Integer | NOT      | -1            | Header height multiplier, set to -1 to disable |
