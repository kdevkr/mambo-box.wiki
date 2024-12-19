> https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html

- 사용자 인증 및 토큰 발급을 Frontend Channel에서 수행한다면 서비스 애플리케이션에서는 리소스 서버에 대한 토큰 검증 설정만 수행해도 된다
- JWT 토큰에 대한 검증을 위해서 리소스를 가지고 있는 Keycloak 서버의 JWKs를 통해 퍼블릭 키를 가져온 후 검증한다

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
        issuer-uri: "${keycloak.issuer-uri}"

keycloak:
  issuer-uri: https://[keycloak-hostname]/realms/[realm]
  jwk-set-uri: "${keycloak.issuer-uri}/protocol/openid-connect/certs"
```

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.oauth2ResourceServer(oauth2 ->
            oauth2.jwt(jwt -> jwt
                    .jwkSetUri(keycloakProperties.getJwkSetUri())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())));
    return http.build();
}

@Bean
public JwtDecoder jwtDecoder() {
    return NimbusJwtDecoder
            .withJwkSetUri(keycloakProperties.getJwkSetUri())
            .build();
}

private JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtAuthenticationConverter jwtConverter = new JwtAuthenticationConverter();
    jwtConverter.setJwtGrantedAuthoritiesConverter(new KeycloakJwtRoleConverter());
    return jwtConverter;
}

private static class KeycloakJwtRoleConverter implements Converter<Jwt, Collection<GrantedAuthority>> {
    private static final String ROLE_PREFIX = "ROLE_";

    @Override
    public Collection<GrantedAuthority> convert(Jwt jwt) {
        Set<String> roles = new HashSet<>();

        // TODO: extract granted role from JWT Claims.

        return roles.stream()
                .map(role -> new SimpleGrantedAuthority(ROLE_PREFIX + role))
                .collect(Collectors.toList());
    }
}
```

#### JwtAuthenticationConverter

- JwtAuthenticationConverter 에서 사용될 KeycloakJwtRoleConverter 를 작성함으로써 JWT 토큰에 대한 애플리케이션 권한을 설정
- Keycloak 에서는 roles, realm_access, resource_access 가 claims 에 포함되어있으므로 필요시 GrantedAuthority 로 추가하면 된다

#### 오류 및 예외 상황 케이스

- 기본적으로 BearerTokenAuthenticationEntryPoint를 통해 오류에 대한 내용이 WWW-Authenticate 응답 헤더에 포함된다
- PermitAll 인 경로에 대해서도 Authorization 헤더에 Bearer Token이 포함되는 경우 토큰 검증을 수행하면서 401 Unauthorized가 발생할 수 있다

#### JwtDecoder 와 JwkSetUri

- issuer-uri 와 jwk-set-uri를 명시적으로 지정하는 이유는 인증 서버에서 발급하는 토큰에 iss 정보가 포함되지 않거나 iss를 통해 jwks_uri 정보를 가져오지 못하는 경우에 대한 조치이므로 리소스 서버가 Keycloak 인 경우는 생략해도 된다

#### References

- https://erkanyasun.medium.com/securing-your-spring-boot-3-x-application-with-oauth2-and-spring-security-4cf948ba2d4e
- https://medium.com/@dilankacm/spring-security-architecture-explained-with-jwt-authentication-example-spring-boot-5cc583a9aeac
- https://blog.octalabs.com/enhancing-security-in-spring-boot-managing-multiple-jwt-issuers-b8d74e2c71c4
- https://github.com/ivangfr/spring-boot-nginx-keycloak-cluster/blob/main/simple-service/src/main/java/com/ivanfranchin/simpleservice/security/JwtAuthenticationTokenConverter.java