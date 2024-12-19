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