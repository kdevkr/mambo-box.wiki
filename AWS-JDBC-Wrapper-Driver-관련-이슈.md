#### AWS JDBC Wrapper Driver 관련 몇가지 이슈

```java
Possibly consider using a shorter maxLifetime value
org.postgresql.util.PSQLException: FATAL: PAM authentication failed for user "iam_user" at
```

- 일시적으로 JDBC 커넥션을 연결할 수 없는 증상 (WireGuard 클라이언트 아이피 충돌 문제)
- 잠자기 모드 이후 사용중인 커넥션에서 IAM 인증이 올바르지 않는 현상 (IamAuthConnectionPlugin 에서 토큰을 갱신하지 못함)
- HikariCP의 max-lifetime을 기본값 30분 보다 작게 설정 (wait_timeout은 MySQL 설정 옵션)
- HikariCP의 keepalive-time을 IAM 플러그인의 iamExpiration 의 기본값 15분보다 작게 설정



#### AWS JDBC Wrapper 로그 활성화

```yaml
spring.datasource.hikari:
  data-source-properties:
    wrapperLoggerLevel: finest
    wrapperLogUnclosedConnections: true
    tcpKeepAlive: true
logging.level:
  com.zaxxer.hikari.HikariConfig: trace
  software.amazon.jdbc.hostlistprovider.RdsHostListProvider:  trace
  software.amazon.jdbc.plugin.DefaultConnectionPlugin:  trace
  software.amazon.jdbc.plugin.iam.IamAuthConnectionPlugin: trace
```


#### 참고 링크

- [AWS Advanced JDBC Driver Parameters](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/UsingTheJdbcDriver.md#aws-advanced-jdbc-driver-parameters)
- https://github.com/aws/aws-advanced-jdbc-wrapper/issues/908#issuecomment-1971880543