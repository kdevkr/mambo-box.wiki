#### 디바이스에서 AWS IoT 엔드포인트로 인증하기 위한 사전 작업

시스템에서 관리중인 자원(디바이스)에 대한 사물을 레지스트리에 생성하고 디바이스에서 사용하기 위한 인증서를 발급한 후 사물에 인증서를 연결해두어야 디바이스는 인증서를 사용하여 IoT 엔드포인트에 인증할 수 있다.

1. 레지스트리 사물 생성
2. IoT X.509 클라이언트 인증서 발급
3. X.509 클라이언트 인증서를 사물에 연결
4. 사물에 연결된 X.509 클라이언트 인증서로 IoT 엔드포인트에 인증

#### IoT X.509 클라이언트 인증서 관리

AWS IoT 엔드포인트에 인증하기 위해 사용되는 X.509 클라이언트를 관리하는 기능으로 사용자 계정에 대한 비밀번호와 같으므로 보안 관점에서 주기적으로 인증서를 교체하는 작업을 수행하는 것이 권고된다.

- 사물에 등록된 인증서를 사용하기 전까지 비활성화
- 신규 인증서 발급
- 인증서 교체로 인해 더이상 사용되지 않는 인증서 회수


#### 클라이언트 인증

AWS IoT 에서는 클라이언트 인증을 위해 3가지 옵션으로 인증 주체(Principal)를 지원

- X.509 클라이언트 인증서
- IAM Role
- Amazon Cognito ID



자바 SDK
https://github.com/aws/aws-iot-device-sdk-java-v2

자바 SDK 샘플 예제
https://github.com/aws/aws-iot-device-sdk-java-v2/tree/main/samples

AWS IoT Core SDK 필요 권한
https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsiot.html#awsiot-actions-as-permissions


사물 연결을 위한 X.509 클라이언트 인증서 생성
https://docs.aws.amazon.com/iot/latest/apireference/API_CreateKeysAndCertificate.html#API_CreateKeysAndCertificate_RequestSyntax

AWS IoT 루트 CA 인증서
https://docs.aws.amazon.com/iot/latest/developerguide/server-authentication.html#server-authentication-certs


#### Mac 에서의 TLS 동작
[Mac-Only TLS Behavior](https://github.com/aws/aws-iot-device-sdk-java-v2?tab=readme-ov-file#mac-only-tls-behavior) 정보에 따르면, 맥에서는 키 체인에서 인증서 키 페어를 가져오므로 프로그래밍 방식으로 전달한 키는 무시된다.


#### 비활성화 상태로 인증서를 만드는 경우
비활성화 상태로 인증서를 만드는 경우 1시간 후 만료되는 certificateOwnershipToken 이 발급되며 해당 시간동안 사용되지 않으면 생성된 인증서는 파기(Delete)된다.

#### IoT 디바이스 MQTT 권한 정책
[권한 정책](https://docs.aws.amazon.com/ko_kr/iot/latest/developerguide/example-iot-policies.html) 중 `iot:Connect`, `iot:Publish`, `iot:Receive` 권한이 필요하다.

- Connect : IoT Core 메시지 브로커에 연결할 수 있는 권한으로 클라이언트 아이디는 중복될 수 없다.
- Publish : 메시지 브로커에 메시지를 보낼 수 있는 권한
- Receive : 메시지 브로커로부터 메시지를 수신할 수 있는 권한

#### IoT Device 에서 MQTT5 클라이언트를 만들때

> While MQTT5 clients can be created without the use of a MQTT5 client builder, it is strongly recommended to use a MQTT5 client builder when connecting to AWS IoT Core.

AWS IoT Core 디바이스 엔드포인트로 연결할 때에는 MQTT5 클라이언트 빌더로 만드는 것을 권장

AWS IoT Core 디바이스 엔드포인트는 AWS IoT Core의 데이터 플레인 엔드포인트(Data-ATS)이다.