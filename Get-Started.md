## Dependencies ##

* Java 17 or higher
* Spring boot 3.0.0 or higher

## Maven Integration ##

```xml
<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>spring-boot-starter-excel-repository</artifactId>
    <version>3.0.0</version>
</dependency>
```

## Minimal dependencies ##
- @EnableExcelRepositories annotation

```java
@EnableExcelRepositories
@SpringBootApplication
public class SpringBootStarterExcelRepositoryTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringBootStarterExcelRepositoryTestApplication.class, args);
    }
}
```