일반적으로 `(EXTRACT(EPOCH FROM timestamp) * 1000) :: BIGINT`와 `TO_TIMESTAMP(epoch_millis :: BIGINT / 1000) :: TIMESTAMP` 같은 방식으로 Timestamp와 숫자 단위의 형태로 변환하는 과정에서 초 단위로 환산되기 때문에 밀리초 단위의 값이 저장되더라도 유실된다.

> 관계형 데이터베이스가 밀리초 단위의 정밀도를 저장할 수 있지만 대부분의 시스템에서 초 단위까지만 표기되는 것이 스펙인 편이다.

#### Solutions
만약, 일부 데이터가 밀리초 단위의 정밀도까지 제공되어야한다면 아래와 같이 사용자 정의 함수로 만들어서 처리할 수 있다.

```sql
CREATE OR REPLACE FUNCTION timestamp_to_milliseconds(ts TIMESTAMP)
  RETURNS bigint AS $$
BEGIN
  RETURN (EXTRACT(EPOCH FROM ts) * 1000 + DATE_PART('millisecond', ts))::BIGINT;
END;
$$ LANGUAGE plpgsql;
```

```sql
CREATE OR REPLACE FUNCTION milliseconds_to_timestamp(ms BIGINT)
  RETURNS TIMESTAMP AS $$
BEGIN
  RETURN TIMESTAMP 'epoch' + ms * INTERVAL '1 millisecond';
END;
$$ LANGUAGE plpgsql;
```

> 출처: chat.openai.com