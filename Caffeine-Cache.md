#### 스프링 부트 프로젝트는 Caffeine Cache 를 기본적으로 포함하고 있다.

```kts
implementation("org.springframework.boot:spring-boot-starter-cache")
implementation("com.github.ben-manes.caffeine:caffeine")
```

![image](https://github.com/user-attachments/assets/129e34dc-9bfd-4bb8-b418-7dd996b6d39d)

- If Caffeine is present, a [CaffeineCacheManager](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/cache/caffeine/CaffeineCacheManager.html) (provided by the spring-boot-starter-cache starter) is auto-configured.
- Caffeine uses the [Window TinyLfu](https://github.com/ben-manes/caffeine/wiki/Efficiency) policy to provide a near optimal hit rate.

#### Setup

```java
@EnableCaching
@SpringBootApplication
public class Application {}
```
```yaml
spring.cache:
  type: caffeine
  caffeine.spec: maximumSize=1000,expireAfterAccess=PT5M
  cache-names: category, book

# for trace caching
logging.level.org.springframework.cache: trace 
```

- CaffeineSpec : https://github.com/ben-manes/caffeine/wiki/Specification

#### References
- https://docs.spring.io/spring-boot/reference/io/caching.html#io.caching.provider.caffeine
- https://www.baeldung.com/java-caching-caffeine
- https://www.baeldung.com/spring-boot-caffeine-cache
- [니들이 caffeine 맛을 알아?](https://medium.com/naverfinancial/%EB%8B%88%EB%93%A4%EC%9D%B4-caffeine-%EB%A7%9B%EC%9D%84-%EC%95%8C%EC%95%84-f02f868a6192)


