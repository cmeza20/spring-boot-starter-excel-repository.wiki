```yml
spring:
  excel:
    repository:
      loggable: false
      excel-folder: 'classpath:/excel/**'
      global-sheet-configuration-bean: ''
      global-excel-configuration-bean: ''
      global-style-configuration-bean: ''
      only-method-declared-annotations: false
      only-declared-methods: false
      only-parameter-declared-annotations: false
      dsl:
        to-model:
          [CLASS NAME]
            [METHOD NAME]:
              [Annotations ATTRS]
        to-excel:
          [CLASS NAME]
            [METHOD NAME]:
              [Annotations ATTRS]        
```


| ATTRIBUTE                                                  | TYPE    | DEFAULT VALUE      | DESCRIPTION                                                                           |
|------------------------------------------------------------|---------|--------------------|---------------------------------------------------------------------------------------|
| spring.excel.repository.loggeable                           | Boolean | FALSE              | Print information about the method and its result to the console, globally |
| spring.excel.repository.excel-folder | String | classpath:/excel/** | Directory path from which properties are automatically imported |
| spring.excel.repository.global-sheet-configuration-bean     | String  | | Global sheet configuration                         |
| spring.excel.repository.global-excel-configuration-bean     | String  | | Global excel configuration                         |
| spring.excel.repository.global-style-configuration-bean     | String[]  | | Global style configuration                         |
| spring.excel.repository.only-method-declared-annotations     | Boolean  | FALSE              | Search only for annotations declared in the method                         |
| spring.excel.repository.only-declared-methods     | Boolean  | FALSE              | Search only declared methods                         |
| spring.excel.repository.only-parameter-declared-annotations     | Boolean  | FALSE              | Search only annotations declared in the parameter                         |
| spring.excel.repository.dsl.to-model     | Map<String, ToModel>  | | DSL @ToModel annotation by method name                         |
| spring.excel.repository.dsl.to-excel     | Map<String, ToModel>  | | DSL @ToExcel annotation by method name                         |