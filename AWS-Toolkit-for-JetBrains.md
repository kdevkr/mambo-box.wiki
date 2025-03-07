AWS_PROFILE 환경 변수는 [기본 프로파일을 지정하는 옵션](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-profiles.html)인데 [AWS Toolkit for IntelliJ IDEA](https://aws.amazon.com/ko/intellij/)의 `AWS Connection` 은 `AWS_PROFILE`이 아닌 `AWS_SESSION_TOKEN` 환경 변수로 임시 크레덴셜을 설정하며, [디폴트 크레덴셜 프로바이더 체인 순서](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)에 따라 AWS_PROFILE 보다 AWS_SESSION_TOKEN 환경변수를 우선적으로 사용하게 된다.


- [Credential settings retrieval order](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)
- [Reload profile credentials](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-profiles.html)
- [2.x Environment Variable](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/migration-env-and-system-props.html)
- [Creating a shared credentials file from the AWS Toolkit for JetBrains](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/setup-credentials.html#setup-credentials-first-connect)