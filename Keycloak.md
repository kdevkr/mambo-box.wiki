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