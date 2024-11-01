#### 증상

보안 목적의 AWS WAF가 적용된 인프라 환경에서 AWS IoT Core Endpoint에 대한 SDK에서 아래와 같은 오류가 발생한다. 왜?...

```java
Unable to execute HTTP request: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

- Host: iot.ap-northeast-2.amazonaws.com
- SDK : [aws-java-sdk-iot](https://github.com/aws/aws-sdk-java/tree/master/aws-java-sdk-iot)

#### 임시 방편

```java
static {
    System.setProperty(SDKGlobalConfiguration.DISABLE_CERT_CHECKING_SYSTEM_PROPERTY, "true");
}
```
> -Dcom.amazonaws.sdk.disableCertChecking=true

#### 테스트 방법

```sh
java -jar java-keystore-test-0.1.0.jar https://self-signed.badssl.com/
```

- https://github.com/UniconLabs/java-keystore-ssl-test
- https://github.com/chromium/badssl.com

> [Amazon Trust Services](https://www.amazontrust.com/repository/) 에서 제공하는 테스트 주소로는 확인 불가

#### 서버 인증서 체인을 확인하는 방법

```sh
openssl s_client -showcerts -connect iot.ap-northeast-2.amazonaws.com:443 >/dev/null
```

#### JDK 키스토어 CA 인증서 목록 추출 방법

```sh
# 설치해서 사용중인 JDK
keytool -v -list -cacerts -storepass changeit

# 다운로드 받은 JDK
keytool -v -list -keystore /Downloads/amazon-corretto-11.0.24.8.1-linux-aarch64/lib/security/cacerts -storepass changeit
```