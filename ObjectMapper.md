#### DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES
```sh
Caused by: com.fasterxml.jackson.databind.exc.UnrecognizedPropertyException: Unrecognized field "mfa_secretkey" (class com.example.jpa.UserEntity$Metadata), not marked as ignorable (2 known properties: "status", "alarmInterval"])
 at [Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); line: 1, column: 40] (through reference chain: com.example.jpa.UserEntity$Metadata["mfa_secretkey"])
```
- @JsonIgnoreProperties(ignoreUnknown = true)
- DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES
- spring.jackson.deserialization.fail-on-unknown-properties → 먹히지 않음 왜? 🤔
  - https://github.com/spring-projects/spring-boot/issues/33870#issuecomment-1386822021
  - https://elvisciotti.medium.com/hibernate-6-how-to-customize-json-field-serializer-to-support-localdatetime-spring-boot-3-config-a8c5bdc1732d
- https://www.baeldung.com/jackson-deserialize-json-unknown-properties
- https://www.baeldung.com/spring-boot-customize-jackson-objectmapper

#### OffsetDateTime Serializer
Jackson 에서 자바 8 Date/Time API에 대해서 처리하기 위해서는 JSR-310 모듈이 필요하다.

- JavaTimeModule: https://mvnrepository.com/artifact/com.fasterxml.jackson.datatype/jackson-datatype-jsr310/2.17.2
- Spring Boot 3 에서는 JSON 스타터에서 기본적으로 JSR-310 의존성을 가지고 있다.
- https://www.baeldung.com/java-jackson-offsetdatetime


#### ObjectMapper 인스턴스 생성 시 Jackson2ObjectMapperBuilder를 사용해야하는 이유
- jdk8, jsr310, joda, kotlin module 등 클래스패스에 존재하는 모듈을 자동으로 추가해줌

#### JsonTypeInfo, JsonSubTypes, JsonCreator