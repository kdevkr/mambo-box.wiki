#### Dependencies
Spring Boot 2.3.12.RELEASE
```gradle
implementation 'io.springfox:springfox-swagger-ui:2.9.2'
implementation 'io.springfox:springfox-bean-validators:2.9.2'
implementation('io.springfox:springfox-swagger2:2.9.2') {
    exclude group: 'io.swagger', module: 'swagger-annotations'
    exclude group: 'io.swagger', module: 'swagger-models'
}

implementation 'io.swagger:swagger-annotations:2.9.2'
implementation 'io.swagger:swagger-models:2.9.2'
```

#### Caused By
스프링 애플리케이션 실행 시 자동으로 만들어지는 스웨거 문서(swagger-ui.html)에서 특정 API에 대해서 선택하는 경우 `Resolver erorr at ... schema.$ref` 와 같은 오류가 발생하였다. 개발자 도구로 확인해본결과 @ApiModel에 명시된 값을 URL로 호출하고 있었다. 당연하게도 해당 URL 엔드포인트는 존재하지 않아 404 응답을 받았으며 스웨거 문서에는 응답 모델에 null로 표기가 된 상황이다.

```java
@Data
public class ApiResponse {
    private int status;
    private String reason;

    @Data
    public static class Detail {
        private ZonedDateTime rfc3339Timestamp;
        private long timestamp;
    }
}
```

위와 같이 OpenAPI에 대한 응답 결과가 Bean 모델로 정의되어 있을 때 스웨거 문서 상 표기되는 모델 정보에는 Detail이 다른 클래스의 정보로 표기되는 사유가 있었다. 그것을 보완하기 위하여 @ApiModel을 사용하여 기본 클래스명이 아닌 특정 값으로 정의되도록 하였으나 Resolver Error가 발생한 것이다.

```java
@ApiModel
@Data
public class ApiResponse {
    private int status;
    private String reason;

    @ApiModel("ApiResponse.Detail")
    @Data
    public static class Detail {
        private ZonedDateTime rfc3339Timestamp;
        private long timestamp;
    }
}
```

#### Solutions
@ApiModel에 정의하는 값에 `콤마(.)`가 포함되는 경우 URL로 요청되며 다른 문자로 표현하면 정상적으로 Definitions에 정의가 되고 오류가 발생하지 않았다. 자바 파일이 클래스로 변환되면 Nested 형태의 클래스는 ApiResponse$Detail.class와 같은 형태의 파일로 만들어지므로 `ApiResponse$Detail`이 되도록 수정하였다.

```java
@ApiModel
@Data
public class ApiResponse {
    private int status;
    private String reason;

    @ApiModel("ApiResponse$Detail")
    @Data
    public static class Detail {
        private ZonedDateTime rfc3339Timestamp;
        private long timestamp;
    }
}
```

> [TypeNameResolver](https://github.com/swagger-api/swagger-core/blob/master/modules/swagger-core/src/main/java/io/swagger/v3/core/jackson/TypeNameResolver.java)를 커스터마이징하는 방법까지도 찾아보았으나 해결할 수 있는 방법은 꽤나 간단하여 아쉽고도 어이없는 이슈로 보인다.  

※ 해결 방안을 찾던 중 Swagger UI 2.10 버전부터는 `useFgn`(Fully qualifed names)을 지원하는 것도 알게되었으나 버전을 올리는 경우 많은 것이 바뀌어서 시도하지 않았다. 만약, 버전 업그레이드를 고려해야할 정도라면 `springdoc-openapi`의 OpenAPI Spec 3 방식의 문서로 전환하는게 좋을 것 같다.
