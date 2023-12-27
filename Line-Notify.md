https://notify-bot.line.me/

## My Page > Generate access token
서비스 추가 없이 개인용 액세스 토큰으로 알림 기능 제공. 

- `1-on-1 chat with LINE Notify` 또는 `그룹 채팅방` 선택
- 1000 자 이내의 메시지 전송 가능

## Line Notify API Dicument
- https://notify-bot.line.me/doc/en/
- https://notify-bot.line.me/doc/ja/

### API

- 알림 전송 : `POST` https://notify-api.line.me/api/notify
- API 사용량 체크 : `GET` https://notify-api.line.me/api/status

### Limits

- 액세스 토큰 당 1시간 내 1000개의 API 호출 지원 : API 문서 상 `API Rate Limit` 확인
- 응답 헤더 중 `X-RateLimit-Remaining` 로 남아있는 호출 수 체크 가능

## References

- [커맨드 라인에서 LINE에 메시지를 보낼 수 있는 LINE Notify](https://engineering.linecorp.com/ko/blog/using-line-notify-to-send-messages-to-line-from-the-command-line)
- [Node.js와 Python으로 LINE Notify 사용해보기(1) - 기본](https://engineering.linecorp.com/ko/blog/line-notify-with-node-js-python-1-basic)
