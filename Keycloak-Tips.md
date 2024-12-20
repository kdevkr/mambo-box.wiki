- User Federation 된 사용자의 비밀번호를 변경하는 경우 키클록 DB에 동기화된 정보만 변경되므로 User Federation 을 위해서 작성한 UserStorageProvider에 CredentialInputUpdater 인터페이스를 구현해야한다.

- 이메일을 Username 으로 사용하는 경우에 User Federation 구현에 따라 이메일 정보가 포함되지 않을 수 있다. 이 경우에는 아이디가 이메일 형식이어도 비밀번호 변경을 위한 UPDATE_PASSWORD 메일을 보낼 수 없다.

- EventListenerProvider를 구현하면 여러가지 이벤트를 가로채어 원하는 동작을 수행할 수 있는데 UPDATE_PASSWORD 이벤트 내에는 사용자가 변경한 비밀번호 평문이 존재하지 않는다.

- Realm의 Unmanaged Attributes 옵션을 활성화하고 사용자가 Custom Attributes를 가지고 있더더라도 클라이언트 스코프에 커스텀 사용자 속성에 대한 매퍼를 설정하여야 한다. 이때 별도의 클라이언트 스코프를 추가하지 않고 profile 스코프에 설정하는 것이 좋아보인다.