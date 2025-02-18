Jackson 라이브러리에서 제공하는 여러가지 어노테이션 중에서 [@JsonUnwrapped](https://fasterxml.github.io/jackson-annotations/javadoc/2.8/com/fasterxml/jackson/annotation/JsonUnwrapped.html)는 풀어진 형태(flatten)의 문자열로 직렬화되도록 지원하고 있다.

그러나, 코틀린 기반에서 `@field:@JsonUnwrapped`를 사용해도 적용되지 않았는데 알고보니 @JsonUnwrapped 는 Getter와 Setter가 포함되지 않는 [Map 이라면 지원하지 않는](https://stackoverflow.com/a/18043785)다더라.

모델 클래스에 Map 으로 이루어진 필드를 flatten 하게 직렬화하고자 하는 경우라면, @JsonAnyGetter와 @JsonAnySetter를 사용해서 Getter와 Setter를 만들어야한다.