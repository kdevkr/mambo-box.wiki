#### 문제 상황
Sentinel One 이라는 EDR 보안 솔루션 설치로 인해 레디스 서버의 메모리 부족으로 인하여 서비스 접속이 불가능한 상황이 발생했다. 애플리케이션 과 엔진엑스 로그에는 별다른 오류가 발생하지 않았고 서비스 요청에 대해서는 504 Gateway Timeout 이라는 메시지가 표시된 상황이다. 엔진엑스에서 사용자 요청을 백엔드 애플리케이션으로 리버스 프록시를 수행할 때 일정 시간동안 응답을 받지 못하여 504 응답으로 처리하는 상황이다.

#### 상태 분석
- 애플리케이션 실행 시 레디스 클라이언트 연결 정상
- 레디스 서버의 메모리는 1G로 작은 인스턴스를 사용하여 비용을 최소화된 상태
- 스프링 부트 데이터 레디스의 타임아웃 설정은 기본값 상태 → 💥 Lettuce 클라이언트 커넥션 풀에 대해 무기한 대기

```yml application.yml
spring.data.redis:
  timeout:
  lettuce.pool.max-wait: -1ms
```

#### 예상 원인
보안 EDR 솔루션 설치로 인해 인스턴스 사양이 낮았던 레디스 서버의 메모리 점유율이 높아져서 서버 자체의 메모리 부족으로 인해 레디스 서버의 응답이 원활하지 않은 상태가 됨에 따라 레디스 클라이언트(Lettuce)의 커넥션을 획득하기 위해서 무작정 대기하다가 Nginx가 응답을 받지 못해 504 Gateway Timeout 처리를 했을 것이다.

#### 관련 링크
- https://lettuce.io/core/release/reference/
- https://github.com/spring-projects/spring-data-redis