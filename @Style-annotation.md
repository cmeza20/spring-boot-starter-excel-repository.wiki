### Annotation
```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Repeatable(Styles.class)
@Documented
public @interface Style {
    String name();

    HorizontalAlignment horizontalAlignment() default HorizontalAlignment.GENERAL;

    VerticalAlignment verticalAlignment() default VerticalAlignment.BOTTOM;

    BorderStyle borderStyle() default BorderStyle.NONE;

    FillPatternType fillPatternType() default FillPatternType.NO_FILL;

    boolean hidden() default false;

    boolean locked() default false;

    boolean quotePrefixed() default false;

    boolean wrapText() default false;

    boolean shrinkToFit() default false;

    short dataFormat() default -1;

    short rotation() default -1;

    short indention() default -1;

    IndexedColors borderColor() default IndexedColors.AUTOMATIC;

    IndexedColors fillForegroundColor() default IndexedColors.AUTOMATIC;

    IndexedColors fillBackgroundColor() default IndexedColors.AUTOMATIC;

    Font font() default @Font();
}
```
### Examples
```java
// IN MODELS
@Data
@Style(name = "customHeaderStyleConfiguration")
public class Title {

}

// IN REPOSITORIES
@ExcelRepository
public interface ToExcelRepository {

    @ToExcel
    @Style(name = "customColumnStyle")   
    Path titleReportWithAnnotationAndStyles(List<Title> employeeList);
   
}
```

| ATTRIBUTE           | TYPE                | REQUIRED | DEFAULT VALUE               | DESCRIPTION                                                              |
|---------------------|---------------------|----------|-----------------------------|--------------------------------------------------------------------------|
| name                | String              | YES      |                             | Name or alias of the style                                               |
| horizontalAlignment | HorizontalAlignment | NOT      | HorizontalAlignment.GENERAL | Horizontal alignment settings, see values below                          |
| verticalAlignment   | VerticalAlignment   | NOT      | VerticalAlignment.BOTTOM    | Vertical alignment settings, see values below                            |
| borderStyle         | BorderStyle         | NOT      | BorderStyle.NONE            | Border settings, see values below                                        |
| fillPatternType     | FillPatternType     | NOT      | FillPatternType.NO_FILL     | Fill pattern settings, see values below                                  |
| hidden              | Boolean             | NOT      | FALSE                       | Hide the cell                                                            |
| locked              | Boolean             | NOT      | FALSE                       | Lock the cell                                                            |
| quotePrefixed       | Boolean             | NOT      | FALSE                       | Transforms any data type into a literal                                  |
| wrapText            | Boolean             | NOT      | FALSE                       | Wrap text to cell                                                        |
| shrinkToFit         | Boolean             | NOT      | FALSE                       | Adjusts the column width, this feature is not supported for all versions |
| dataFormat          | Short               | NOT      | -1                          | Format code, set to -1 to disable                                        |
| rotation            | Short               | NOT      | -1                          | Rotating text within a cell, set to -1 to disable                        |
| indention           | Short               | NOT      | -1                          | Sets the output to the text inside the cell, set to -1 to disable        |
| borderColor         | IndexedColors       | NOT      | IndexedColors.AUTOMATIC     | Border color                                                             |
| fillForegroundColor | IndexedColors       | NOT      | IndexedColors.AUTOMATIC     | Foreground color                                                         |
| fillBackgroundColor | IndexedColors       | NOT      | IndexedColors.AUTOMATIC     | Background color                                                         |
| font                | @Font               | NOT      | @Font                       | Setting the font for the style using the @Font notation                  |
