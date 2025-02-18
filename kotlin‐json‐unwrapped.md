ObjectMapper의 [@JsonUnwrapped](https://fasterxml.github.io/jackson-annotations/javadoc/2.8/com/fasterxml/jackson/annotation/JsonUnwrapped.html) 로 풀어진 형태(flatten)의 문자열로 직렬화가 가능하다. 그러나, @JsonUnwrapped 는 Getter와 Setter가 포함되지 않는 [Map 이라면 지원하지 않는](https://stackoverflow.com/a/18043785)다.

