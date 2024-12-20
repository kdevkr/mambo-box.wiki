SaaS 또는 마이크로서비스의 경우 멀티 테넌시와 서비스 간 통합 인증을 위해서 키클록(Keycloak)이라는 별도의 서드파티 인증 솔루션을 도입하게 되는 것 같다.

#### TLS 인증서 설정
- KC_HTTPS_CERTIFICATE_FILE
- KC_HTTPS_CERTIFICATE_KEY_FILE

```yaml
services:
  keycloak:
    environment:
      KC_HTTPS_PORT: 8443
      KC_HTTPS_CERTIFICATE_FILE: /opt/keycloak/certs/server.crt
      KC_HTTPS_CERTIFICATE_KEY_FILE: /opt/keycloak/certs/server.key
    volumes:
      - ./certs:/opt/keycloak/certs
```

##### TLS 인증서가 준비되지 않은 경우

TLS 인증서가 준비되지 않아 HTTP 모드로 테스트하고 싶은 경우 아래와 같은 정보들을 참고하여 SSL_REQUIRED 옵션을 비활성화 할 수 있다.

- https://github.com/keycloak/keycloak/discussions/12155#discussioncomment-7414229
- https://stackoverflow.com/a/75827999

```sh
docker compose exec keycloak_web bash

cd /opt/keycloak/bin
./kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin
./kcadm.sh update realms/master -s sslRequired=NONE
```

#### Configuring Keycloak

- KC_로 시작되는 환경 변수로 커스터마이징
- 보안적인 사유로 인하여 KC_HOSTNAME를 통해 [호스트네임](https://www.keycloak.org/server/hostname) 설정을 요구함
- JAVA_OPTS_KC_HEAP 환경 변수로 JVM 옵션 변경
- [TLS 인증서를 한시간마다 다시 로드](https://www.keycloak.org/server/enabletls#_certificate_and_key_reloading)하여 갱신(KC_HTTPS_CERTIFICATES_REALOD_PERIOD: 1h)

#### 인증 과정

- https://[호스트네임]:8080/realms/[렐름]
- https://[호스트네임]:8080/realms/[렐름]/.well-known/openid-configuration
- https://[호스트네임]:8080/realms/[렐름]/protocol/openid-connect/auth?response_type=code&client_id=[클라이언트 아이디]&redirect_url=[리다이렉트 URL]

#### with Spring Boot

- [Keycloak Spring Adapter for Spring Boot 2](https://mvnrepository.com/artifact/org.keycloak/keycloak-spring-boot-starter/25.0.3)
- [Spring Security OAuth2 for Spring Boot 3](https://developers.redhat.com/articles/2023/07/24/how-integrate-spring-boot-3-spring-security-and-keycloak#spring_boot_3)
- [Keycloak JavaScript Adapter for front-channel](https://www.keycloak.org/securing-apps/javascript-adapter)

#### [OIDC Layers](https://www.keycloak.org/securing-apps/oidc-layers)

```
https://localhost:8080/realms/master/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=https%3A%2F%2Flocalhost:8080%2Fadmin%2Fmaster%2Fconsole%2F&state=5783f62d-04cf-4656-89f4-6b79a923df5a&response_mode=query&response_type=code&scope=openid&nonce=2643c1da-9ddb-407b-bf42-5dba5d2493ae&code_challenge=sjmgekm3VmhQiRJKp9gwIxPy_CHnU12ABHv-Vlliao4&code_challenge_method=S256
```

- Configuration: https://localhost:8080/realms/[렐름]/.well-known/openid-configuration
- Authorization: https://localhost:8080/realms/[렐름]/protocol/openid-connect/auth
- Obtain Token: https://localhost:8080/realms/[렐름]/protocol/openid-connect/token
- Userinfo: https://localhost:8080/realms/[렐름]/protocol/openid-connect/userinfo
- Logout: https://localhost:8080/realms/[렐름]/protocol/openid-connect/logout

#### JWT 클레임으로 커스텀 사용자 속성 추가하기

User Federation으로 외부 DB 사용자 정보를 연계하는 경우 액세스 토큰(JWT)의 클레임에 사용자 식별 아이디와 같은 부가 속성을 넣고자 한다면 [Custom User Attributes](https://www.baeldung.com/keycloak-custom-user-attributes)를 추가하고 클라이언트 스코프(scope)에 따라 지정된 매퍼가 사용되도록 지정해야한다.

- Configure > Realm Settings > General > Unmanaged Attributes > Enabled
- 새로운 클라이언트 스코프를 추가하지 않고 기존 profile 스코프에 커스텀 속성을 추가
- [Custom Protocol Mapper](https://www.baeldung.com/keycloak-custom-protocol-mapper)를 직접 구현하여 커스텀 속성에 대한 클레임을 추가


#### OIDC(OpenID Connect)

- OAuth 2.0 프로토콜에서 확장된 인증 매커니즘
- ID Token + Access Token
- https://hudi.blog/open-id/
- https://localhost:8080/realms/[렐름]/account → https://localhost:8080/realms/[realm]/protocol/openid-connect/auth?client_id=account-console...

#### Front Authorization Code Flow

프론트 채널에서 리프레시 토큰을 포함하여 인증 토큰을 발급하는 경우 Authorization Code Flow 를 수행하여야하며 백엔드와 다르게 Redirect URL에 토큰 정보가 포함되므로 PKCE(code_challenge + code-challenge-method) 파라미터를 포함하는게 좋다.

```js
await keycloak.init({
    flow: 'standard',
    onLoad: 'check-sso',
    pkceMethod: 'S256'
})
```

- Clients > Settings > Capability Config > Client authentication : Off
- Clients > Settings > Capability Config > Authorization : Off
- Clients > Settings > Capability Config > Authentication flow > Standard Flow : On
- Clients > Advanced > OpenID Connect Compatibility Modes > Use refresh tokens : On
- Clients > Advanced > Advanced Settings > Proof Key for Code Exchange Code Challenge Method : S256