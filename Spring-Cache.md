https://docs.spring.io/spring-boot/reference/io/caching.html

#### Cacheable

```java
@Cacheable(cacheNames="[cache-name]", keyGenerator="cacheKeyGenerator", unless="#result == null")
```

- [A Guide To Caching in Spring](https://www.baeldung.com/spring-cache-tutorial)
- [@EqualsAndHashCode](https://projectlombok.org/features/EqualsAndHashCode)


#### CacheEvict
```java
@CacheEvict(cacheNames="[cache-name]", allEntries = true)
```
- [Cache Eviction in Spring Boot](https://www.baeldung.com/spring-boot-evict-cache)


#### ETC

- [Get All Cached Keys with Caffeine Cache in Spring Boot](https://www.baeldung.com/spring-boot-caffeine-spring-get-all-keys)
- [Spring Boot and Caffeine Cache](https://www.baeldung.com/spring-boot-caffeine-cache)
- [Using Multiple Cache Managers in Spring](https://www.baeldung.com/spring-multiple-cache-managers)