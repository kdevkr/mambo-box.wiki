#### 디바이스에서 AWS IoT 엔드포인트로 인증하기 위한 사전 작업

1. 디바이스에 대한 사물을 레지스트리에 생성
2. 사물에 연결할 IoT 클라이언트 인증서 발급
3. 클라이언트 인증서를 사물에 연결
4. 사물에 연결된 X.509 클라이언트 인증서로 IoT 엔드포인트에 인증
5. 인증서 취소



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