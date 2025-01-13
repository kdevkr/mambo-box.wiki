스프링 부트 3 버전 부터는 Actuator Endpoint 에서 keys-to-sanitize 에 의한 키 패턴이 아닌 Role 기반으로 동작한다.  
애플리케이션에서 사용되는 일부 민감 정보를 보호하고자 한다면 SanitizingFunction 인터페이스를 구현하여 빈으로 등록해야한다.

```java
// Spring Boot 2
@ConfigurationProperties("management.endpoint.env")
public class EnvironmentEndpointProperties {
    private String[] keysToSanitize;

    public EnvironmentEndpointProperties() {
    }

    public String[] getKeysToSanitize() {
        return this.keysToSanitize;
    }

    public void setKeysToSanitize(String[] keysToSanitize) {
        this.keysToSanitize = keysToSanitize;
    }
}
```
```java
// Spring Boot 3
@ConfigurationProperties("management.endpoint.env")
public class EnvironmentEndpointProperties {
    private Show showValues;
    private final Set<String> roles;

    public EnvironmentEndpointProperties() {
        this.showValues = Show.NEVER;
        this.roles = new HashSet();
    }

    public Show getShowValues() {
        return this.showValues;
    }

    public void setShowValues(Show showValues) {
        this.showValues = showValues;
    }

    public Set<String> getRoles() {
        return this.roles;
    }
}
```

- https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide#actuator-endpoints-sanitization
- https://stackoverflow.com/a/77731779
- https://github.com/spring-projects/spring-boot/issues/32156#issuecomment-1470804473
- https://levelup.gitconnected.com/sanitize-actuator-endpoint-with-sprint-boot-3-5e2c4edae1c9