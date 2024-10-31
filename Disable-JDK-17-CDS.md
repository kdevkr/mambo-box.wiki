```sh
// OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
java -Xshare:off -jar app.jar
```

- JDK 12+ : [Default CDS Archives](https://www.baeldung.com/java-12-new-features#cdsArchives)
- https://netmarble.engineering/class-data-sharing-cds-and-layered-jar/
- https://www.youtube.com/watch?v=h5tL8DCOjLI

OpenJDK의 CDS(Class Data Sharing) 옵션이 기본 활성화 되어있어도 [스프링 부트 3.3 부터 CDS 활용을 지원](https://spring.io/blog/2024/08/29/spring-boot-cds-support-and-project-leyden-anticipation)하며 애플리케이션 실행하기 전에 별도의 작업을 수행해야한다.