Amazon API Gateway는 개발자가 쉽게 REST API를 만들 수 있게 제공하는 서비스로 Amazon SQS 서비스와의 통합을 지원.

## 외부 시스템 콜백 처리를 위한 REST API
- 지역 API 엔드포인트 (글로벌인 경우 엣지 최적화 API 엔드포인트)
- Simple Queue Service(SQS) 서비스 통합 시 경로 재정의 사용
- 경로 재정의: `$account_id/$queue_name`
- 실행 역할: `arn:aws:iam::$account_id:role/apig-sqs-send-msg-policy`

#### SQS 대기열에 대한 액세스 정책
API Gateway에서 SQS 서비스의 대기열에 대한 `SQS:SendMessage` 권한을 포함하도록 액세스 정책 설정

```json
{
  "Version": "2012-10-17",
  "Id": "__default_policy_ID",
  "Statement": [
    {
      "Sid": "__owner_statement",
      "Effect": "Allow",
      "Principal": {
        "AWS": [
          "arn:aws:iam::$account_id:role/apig-sqs-send-msg-policy",
          "arn:aws:iam::$account_id:root"
        ]
      },
      "Action": "SQS:*",
      "Resource": "arn:aws:sqs:ap-northeast-2:$account_id:kakao-at-result"
    }
  ]
}
```

### 통합 요청 설정
- URL 요청 헤더 파라미터: 
  - 이름: `Content-Type`
  - 다음에서 매핑됨: `'application/x-www-form-urlencoded'`
- 매핑 템플릿
  - 콘텐츠 유형: `application/json`
  - 템플릿 본문: `Action=SendMessage&MessageBody=$util.urlEncode($input.body)`

### 통합 응답 설정
- 메서드 응답 상태 코드: 200
- 매핑 템플릿
  - 콘텐츠 유형: `application/json`
  - 템플릿 본문: `{}`

### 리소스 정책으로 IP 범위 제한
사내 아이피 및 비즈뿌리오(다우기술) IP 대역만 허용하는 예시

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "execute-api:Invoke",
      "Resource": "arn:aws:execute-api:*"
    },
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "execute-api:Invoke",
      "Resource": "arn:aws:execute-api:*",
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": [
            "125.131.88.0/24",
            "115.71.0.0/16"
          ]
        }
      }
    }
  ]
}
```

### API 배포
- 배포 스테이지의 URL 호출
- 사용자 지정 도메인 이름 으로 API 매핑 구성

## SQS 대기열 처리 예제 만들기
```groovy
dependencies {
    implementation platform('software.amazon.awssdk:bom:2.28.4')
    implementation 'software.amazon.awssdk:arns'
    implementation 'software.amazon.awssdk:sqs'
}
```
- [Amazon SQS examples using SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/java_sqs_code_examples.html)
- [Managing Amazon SQS Queues in Java](https://www.baeldung.com/aws-queues-java)