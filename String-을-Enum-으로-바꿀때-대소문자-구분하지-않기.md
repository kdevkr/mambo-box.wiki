스프링에서 Enum에 대한 데이터 바인딩은 기본적으로 [StringToEnumConverterFactory](https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/core/convert/support/StringToEnumConverterFactory.java) 에 의해 처리된다.

StringToEnumConverterFactory는 Enum.valueOf 로 처리하기 때문에 대소문자를 명확히 구분한다.

만약, 클라이언트의 잘못된 요청에 대해 대소문자를 구분하지 않도록 하고자 한다면 해당 Enum 에 대한 Converter를 별도로 등록하자.

RequestParam 과 PathVariable은 Enum에 해당되지 않는 문자열이 전달되면 MethodArgumentTypeMismatchException이 발생한다.

- java.lang.IllegalArgumentException: Not enum constant xxx.CustomEnum.ABCD

