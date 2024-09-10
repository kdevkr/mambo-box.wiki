## 오랫동안 사용하지 않았던 JPA 사용해보기!

### JPA 관련 애플리케이션 속성 설정
```yaml
spring:
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: none
    properties:
      hibernate:
        boot.allow_jdbc_metadata_access: false
    open-in-view: false
    database-platform: org.hibernate.dialect.PostgreSQLDialect
  datasource:
    url: jdbc:postgresql://[hostname]:5432/[database]
    hikari:
      jdbc-url: ${spring.datasource.url}
    username: [user]
    password: [password]
```
