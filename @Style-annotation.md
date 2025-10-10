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

### HorizontalAlignment

| ATTRIBUTE        |
|------------------|
| GENERAL          |
| LEFT             |
| CENTER           |
| RIGHT            |
| FILL             |
| JUSTIFY          |
| CENTER_SELECTION |
| DISTRIBUTED      |

### VerticalAlignment

| ATTRIBUTE   |
|-------------|
| TOP         |
| CENTER      |
| BOTTOM      |
| JUSTIFY     |
| DISTRIBUTED |

### BorderStyle

| ATTRIBUTE           |
|---------------------|
| NONE                |
| NONE                |
| THIN                |
| MEDIUM              |
| DASHED              |
| DOTTED              |
| THICK               |
| DOUBLE              |
| HAIR                |
| MEDIUM_DASHED       |
| DASH_DOT            |
| MEDIUM_DASH_DOT     |
| DASH_DOT_DOT        |
| MEDIUM_DASH_DOT_DOT |
| SLANTED_DASH_DOT    |

### FillPatternType

| ATTRIBUTE           |
|---------------------|
| NO_FILL             |
| SOLID_FOREGROUND    |
| FINE_DOTS           |
| ALT_BARS            |
| SPARSE_DOTS         |
| THICK_HORZ_BANDS    |
| THICK_VERT_BANDS    |
| THICK_BACKWARD_DIAG |
| THICK_FORWARD_DIAG  |
| BIG_SPOTS           |
| BRICKS              |
| THIN_HORZ_BANDS     |
| THIN_VERT_BANDS     |
| THIN_BACKWARD_DIAG  |
| THIN_FORWARD_DIAG   |
| SQUARES             |
| DIAMONDS            |
| LESS_DOTS           |
| LEAST_DOTS          |

### IndexedColors

| ATTRIBUTE           |
|---------------------|
| BLACK1              |
| WHITE1              |
| RED1                |
| BRIGHT_GREEN1       |
| BLUE1               |
| YELLOW1             |
| PINK1               |
| TURQUOISE1          |
| BLACK               |
| WHITE               |
| RED                 |
| BRIGHT_GREEN        |
| BLUE                |
| YELLOW              |
| PINK                |
| TURQUOISE           |
| DARK_RED            |
| GREEN               |
| DARK_BLUE           |
| DARK_YELLOW         |
| VIOLET              |
| TEAL                |
| GREY_25_PERCENT     |
| GREY_50_PERCENT     |
| CORNFLOWER_BLUE     |
| MAROON              |
| LEMON_CHIFFON       |
| LIGHT_TURQUOISE1    |
| ORCHID              |
| CORAL               |
| ROYAL_BLUE          |
| LIGHT_CORNFLOWER_BL |
| SKY_BLUE            |
| LIGHT_TURQUOISE     |
| LIGHT_GREEN         |
| LIGHT_YELLOW        |
| PALE_BLUE           |
| ROSE                |
| LAVENDER            |
| TAN                 |
| LIGHT_BLUE          |
| AQUA                |
| LIME                |
| GOLD                |
| LIGHT_ORANGE        |
| ORANGE              |
| BLUE_GREY           |
| GREY_40_PERCENT     |
| DARK_TEAL           |
| SEA_GREEN           |
| DARK_GREEN          |
| OLIVE_GREEN         |
| BROWN               |
| PLUM                |
| INDIGO              |
| GREY_80_PERCENT     |
| AUTOMATIC           |