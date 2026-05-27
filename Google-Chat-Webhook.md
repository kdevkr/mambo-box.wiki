> https://github.com/googleapis/google-cloud-java

`google-cloud-chat` 라이브러리 대신에 `구글 스페이스 > 앱 및 통합 > 웹훅` 을 추가해서 스페이스에 메시지를 전달할 수 있다.

 Webhook URL 형식 : `https://chat.googleapis.com/v1/spaces/{SPACE}/messages?key=...&token=...`

- `SPACE`: 스페이스 아이디
- `key`: 웹훅 식별자
- `token`: 웹훅 인증 토큰

