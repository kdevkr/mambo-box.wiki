> --add-opens=java.base/java.nio=org.apache.arrow.memory.core,ALL-UNNAMED

influxdb3-java 와 같이 apache arrow 라이브러리를 내부적으로 사용하는 경우 리플렉션을 위해 java.nio 패키지 접근을 허용해야한다.

```gradle
application {
    mainClass = 'org.example.Main'
    applicationDefaultJvmArgs = [
        "--add-opens=java.base/java.nio=ALL-UNNAMED",
        "--sun-misc-unsafe-memory-access=allow"
    ]
}
```

- https://docs.influxdata.com/influxdb3/enterprise/reference/client-libraries/v3/java/
- https://arrow.apache.org/java/main/install.html