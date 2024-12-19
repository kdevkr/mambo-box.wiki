```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server'
    implementation 'org.springframework.boot:spring-boot-starter-security'
}
```

```yaml
spring.security:
  oauth2:
    resourceserver:
      jwt:
        issuer-uri: https://[keycloak-hostname]/realms/[realm]
```