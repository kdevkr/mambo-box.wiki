개인정보 보호를 위해 마스킹 처리를 위한 AnnotationIntrospector 에서 아래와 같은 오류가 발생하였다.

```
org.springframework.http.converter.HttpMessageNotWritableException: Could not write JSON: (was com.jayway.jsonpath.PathNotFoundException)
	at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.writeInternal(AbstractJackson2HttpMessageConverter.java:492)
...
...
Caused by: com.fasterxml.jackson.databind.JsonMappingException: (was com.jayway.jsonpath.PathNotFoundException) (through reference chain: com.xxx.RowSet["rows"]->java.util.ArrayList[0]->com.xxx.User["metadata"])
	at com.fasterxml.jackson.databind.JsonMappingException.wrapWithPath(JsonMappingException.java:402)
	at com.fasterxml.jackson.databind.JsonMappingException.wrapWithPath(JsonMappingException.java:361)
	at com.fasterxml.jackson.databind.ser.std.StdSerializer.wrapAndThrow(StdSerializer.java:323)
	at com.fasterxml.jackson.databind.ser.std.BeanSerializerBase.serializeFields(BeanSerializerBase.java:780)
	at com.fasterxml.jackson.databind.ser.BeanSerializer.serialize(BeanSerializer.java:178)
	at com.fasterxml.jackson.databind.ser.impl.IndexedListSerializer.serializeContents(IndexedListSerializer.java:119)
	at com.fasterxml.jackson.databind.ser.impl.IndexedListSerializer.serialize(IndexedListSerializer.java:79)
	at com.fasterxml.jackson.databind.ser.impl.IndexedListSerializer.serialize(IndexedListSerializer.java:18)
	at com.fasterxml.jackson.databind.ser.BeanPropertyWriter.serializeAsField(BeanPropertyWriter.java:732)
	at com.fasterxml.jackson.databind.ser.std.BeanSerializerBase.serializeFields(BeanSerializerBase.java:772)
	at com.fasterxml.jackson.databind.ser.BeanSerializer.serialize(BeanSerializer.java:178)
	at com.fasterxml.jackson.databind.ser.DefaultSerializerProvider._serialize(DefaultSerializerProvider.java:479)
	at com.fasterxml.jackson.databind.ser.DefaultSerializerProvider.serializeValue(DefaultSerializerProvider.java:318)
	at com.fasterxml.jackson.databind.ObjectWriter$Prefetch.serialize(ObjectWriter.java:1572)
	at com.fasterxml.jackson.databind.ObjectWriter.writeValue(ObjectWriter.java:1061)
	at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.writeInternal(AbstractJackson2HttpMessageConverter.java:483)
	... 122 common frames omitted
Caused by: com.jayway.jsonpath.PathNotFoundException: null
```

#### 문제원인
- JsonPath.parse 로 반환되는 DocumentContext 의 set 함수는 key 가 존재하지 않을때 PathNotFoundException이 발생한다. 
- jsonpath 유무를 검사하기 위해 read 함수를 사용하고자하는 경우에도 PathNotFoundException이 발생한다.

#### 문제해결
DocumentContext.json() 함수로 LinkedHashMap 을 가져온 뒤 containsKey 로 존재 유무를 검사하여 set 하는 것으로 조치할 수 있다.

> 마스킹을 무조건 하나의 패턴으로만 처리하더라... 어노테이션 필드 항목을 추가하면 데이터 종류에 따라 마스킹 전략을 달리할 수 있지 않을까?