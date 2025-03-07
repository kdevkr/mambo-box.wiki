AWS_PROFILE 환경 변수는 [기본 프로파일을 지정하는 옵션](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-profiles.html)인데 [AWS Toolkit for IntelliJ IDEA](https://aws.amazon.com/ko/intellij/)의 `AWS Connection` 은 `AWS_PROFILE`이 아닌 `AWS_SESSION_TOKEN` 환경 변수로 [임시 자격증명을 설정](https://docs.aws.amazon.com/ko_kr/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)하며, [디폴트 크레덴셜 프로바이더 체인 순서](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)에 따라 AWS_PROFILE 보다 AWS_SESSION_TOKEN 환경변수를 우선적으로 사용하게 된다.


- [Use temporary credentials with AWS resources](https://docs.aws.amazon.com/ko_kr/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)
- [Credential settings retrieval order](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)
- [Reload profile credentials](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-profiles.html)
- [2.x Environment Variable](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/migration-env-and-system-props.html)
- [Creating a shared credentials file from the AWS Toolkit for JetBrains](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/setup-credentials.html#setup-credentials-first-connect)


```java
Error occurred while opening a connection: 'org.postgresql.util.PSQLException: FATAL: PAM authentication failed for user "iam_user"'
[cluster-endpoint]:5432/?DBUser=iam_user&Action=connect&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb*******&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20250307T060442Z&X-Amz-SignedHeaders=host&X-Amz-Expires=900&X-Amz-Credential=******2WAAH%2F20250307%2Fap-northeast-2%2Frds-db%2Faws4_request&X-Amz-Signature=6d0f87518f4e6ed80dc857deb398984f66ba8922bcf150e32471dc4a6fc9679d
```

AWS_SESSION_TOKEN 환경 변수에 의한 임시 크레덴셜 방식은 만료된 토큰인 경우 자동으로 재발급하는 과정을 거치지 않으므로 AWS Connection 으로 자바 애플리케이션을 구동하는 경우 실행 시점의 토큰이 유지되어 오랫동안 사용되지 않으면 AWS JDBC Wrapper의 IAM Authentication 플러그인에서 기본 크레덴셜 프로바이더에 의해 만료된 토큰으로 계속 시도된다. [IAM Authentication 플러그인](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheIamAuthenticationPlugin.md)의 iamExpiration 옵션은 내부 캐시에 대한 설정으로 SigV4 인증 요청의 `X-Amz-Expires` 와는 별개의 값이다.