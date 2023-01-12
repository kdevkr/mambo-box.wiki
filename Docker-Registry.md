```shell
# 도커 레지스트리 로그인 명령어
docker login registry.domain.com -u %username --password-stdin < ~/.docker/password.txt

# 도커 레지스트리 인증서 체인을 확인하는 명령어
openssl s_client -showcerts -connect registry.domain.com:443
```

#### 인증서 문제 관련 링크 모음
- https://github.com/goharbor/harbor/issues/6774#issuecomment-629180046