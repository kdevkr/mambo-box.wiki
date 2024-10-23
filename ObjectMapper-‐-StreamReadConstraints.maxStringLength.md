ObjectMapper로 변환해야할 JSON 크기가 큰 경우 기본값(2000000)을 변경해야한다.

```java
@Configuration
public class JsonConfig {
    static {
        // NOTE: StreamReadConstraints.maxStringLength 확장
        StreamReadConstraints.overrideDefaultStreamReadConstraints(
            StreamReadConstraints.builder()
                .maxStringLength((int) DataSize.ofMegabytes(50L).toBytes())
                .build()
        );
    }
}
```

- [애플리케이션 전역 설정](https://github.com/spring-projects/spring-boot/issues/34709#issuecomment-1593441991)
- [스프링 부트 ObjectMapper 설정](https://github.com/spring-projects/spring-boot/issues/34709#issuecomment-1482939940)