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

### Hibernate Entity Manager 직접 호출하기
테이블을 만들지 않고 간단한 쿼리를 호출하고 싶을때 (예, 데이터베이스 버전 조회)

```java
@PersistenceContext
EntityManager entityManager;

String version = entityManager.createQuery("SELECT version()", String.class).getSingleResult();
```