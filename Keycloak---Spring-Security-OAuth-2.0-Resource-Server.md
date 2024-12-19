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