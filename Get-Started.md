## Dependencies ##

* **Java >= 8**

## Maven Integration ##

```xml
<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>spring-boot-starter-excel-repository</artifactId>
    <version>1.0.0</version>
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