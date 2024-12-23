#### Brute force detection

![image](https://github.com/user-attachments/assets/80d526d9-ea41-4d58-93da-b999031783dd)

- Realm Setting → Security defenses → Brute force detection
- [EventType.USER_DISABLED_BY_TEMPORARY_LOCKOUT](https://www.keycloak.org/docs-api/26.0.7/javadocs/org/keycloak/events/EventType.html#USER_DISABLED_BY_TEMPORARY_LOCKOUT)
- Keycloak Admin REST API 로는 동적으로 임시 잠금 처리 불가 (비활성화 가능)

#### Email Template with Korean

![image](https://github.com/user-attachments/assets/55bb1a26-333f-41a1-adb0-cfc3c1781e9f)

- [한국어](https://github.com/keycloak/keycloak/blob/main/themes/src/main/resources/theme/base/email/messages/messages_en.properties)에 대한 다국어 파일은 기본적으로 포함되지 않음
- [로그인 테마](https://github.com/keycloak/keycloak/blob/main/themes/src/main/resources-community/theme/base/login/messages/messages_ko.properties)에 대해서는 다국어 파일이 존재함
- Realm settings → Localization → Realm overrides 에서 특정 로케일에 대해 다국어 메시지 추가 가능
