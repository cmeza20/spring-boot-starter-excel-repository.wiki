### Annotation

```java

@Target({})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Font {
    String fontName() default "";

    boolean bold() default false;

    boolean italic() default false;

    boolean strikeout() default false;

    short fontHeight() default -1;

    short typeOffset() default -1;

    FontCharset charset() default FontCharset.ANSI;

    IndexedColors color() default IndexedColors.AUTOMATIC;

    FontUnderline underline() default FontUnderline.NONE;

    FontFamily fontFamily() default FontFamily.NOT_APPLICABLE;
}
```

| ATTRIBUTE  | TYPE          | REQUIRED | DEFAULT VALUE             | DESCRIPTION                                                                                                       |
|------------|---------------|----------|---------------------------|-------------------------------------------------------------------------------------------------------------------|
| fontName   | String        | NOT      |                           | Font name                                                                                                         |
| bold       | Boolean       | NOT      | FALSE                     | Makes text bold                                                                                                   |
| italic     | Boolean       | NOT      | FALSE                     | Converts text to italics                                                                                          |
| strikeout  | Boolean       | NOT      | FALSE                     | Apply a strikethrough format                                                                                      |
| fontHeight | Short         | NOT      | -1                        | Sets the font size, to disable set to -1                                                                          |
| typeOffset | Short         | NOT      | -1                        | Get normal,super or subscript.                                                                                    |
| charset    | FontCharset   | NOT      | FontCharset.ANSI          | Font character set, see values below                                                                              |
| color      | IndexedColors | NOT      | IndexedColors.AUTOMATIC   | IndexedColors, see values in: [@Style](https://github.com/cmeza20/spring-boot-starter-excel-repository/wiki/@Style-annotation) |
| underline  | FontUnderline | NOT      | FontUnderline.NONE        | Underline style, see values below                                                                                 |
| fontFamily | FontFamily    | NOT      | FontFamily.NOT_APPLICABLE | Font family, see values below                                                                                     |

### FontCharset

| ATTRIBUTE   |
|-------------|
| ANSI        |
| DEFAULT     |
| SYMBOL      |
| MAC         |
| SHIFTJIS    |
| HANGU       |
| JOHAB       |
| GB2312      |
| CHINESEBIG5 |
| GREEK       |
| TURKISH     |
| VIETNAMESE  |
| HEBREW      |
| ARABIC      |
| BALTIC      |
| RUSSIAN     |
| THAI        |
| EASTEUROPE  |
| OEM         |

### FontUnderline

| ATTRIBUTE         |
|-------------------|
| SINGLE            |
| DOUBLE            |
| SINGLE_ACCOUNTING |
| DOUBLE_ACCOUNTING |
| NONE              |

### FontFamily

| ATTRIBUTE      |
|----------------|
| NOT_APPLICABLE |
| ROMAN          |
| SWISS          |
| MODERN         |
| SCRIPT         |
| DECORATIVE     |