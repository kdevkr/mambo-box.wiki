> https://github.com/googleapis/google-cloud-java  
> https://developers.google.com/workspace/chat/quickstart/webhooks?hl=ko  
> 

`google-cloud-chat` 라이브러리 대신에 `구글 스페이스 > 앱 및 통합 > 웹훅` 을 추가해서 스페이스에 메시지를 전달할 수 있다.

 Webhook URL 형식 : `https://chat.googleapis.com/v1/spaces/{SPACE_ID}/messages?key=...&token=...`

- `SPACE_ID`: 메시지가 전송될 특정 Google Chat 스페이스의 고유 식별자입니다.
- `key`: API 호출 인증 및 스페이스 식별을 위해 웹훅 간에 공유되는 공통 값입니다.
- `token`: : URL의 보안을 유지하기 위해 사용되는 비밀 고유 값입니다. (보안 관리 필수)

