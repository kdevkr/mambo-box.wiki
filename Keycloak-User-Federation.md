키클록(Keycloak)에 사용자 페더레이션(User Federation)을 통해 외부 사용자 DB를 연결하고자 하는 경우 키클록 개발자 가이드에 따라 [User Storage SPI](https://www.keycloak.org/docs/latest/server_development/#_user-storage-spi)를 사용하여 Custom User Provider를 구현

#### Providers Directory

- /opt/keycloak/providers/
- /opt/keycloak/providers/keycloak-custom.jar

#### RemoteUserStorageProvider
[User Storage SPI - Provider capability interfaces](https://www.keycloak.org/docs/latest/server_development/#_provider_capability_interfaces)

- AbstractUserAdapterFederatedStorage
- UserStorageProviderFactory
- UserStorageProvider
- UserLookupProvider
- UserQueryProvider
- UserRegistrationProvider
- CredentialInputValidator
- CredentialInputUpdater
- StorageId.keycloakId

#### CustomEventListenerProvider

키클록의 Event Listener SPI를 통해 키클록에 의해 발생하는 사용자 등록, 로그인, 비밀번호 변경 등에 대한 이벤트를 받아서 원하는 동작을 수행할 수 있도록 구현할 수 있음

> 단, 비밀번호 변경 이벤트에서는 사용자가 입력한 비밀번호 평문을 포함하고 있지 않으므로 사용자 페더레이션 DB에 대한 비밀번호 업데이트는 CredentialInputUpdater SPI의 updateCredential 함수를 통해 수행해야한다

#### References
- [Keycloak - Configuring providers](https://www.keycloak.org/server/configuration-provider)
- [Using Custom User Providers with Keycloak](https://www.baeldung.com/java-keycloak-custom-user-providers)
