```http
Server-Timing: Exec;dur=30
```
- [Server Timing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Server-Timing) API
- [duration](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceServerTiming/duration) 단위는 ms
- 크롬 브라우저에서는 첫 패킷을 받기 까지의 시간을 기본적으로 제공함
- Server-Timing 헤더에 구간별 소요시간을 프론트까지 제공할 수 있음