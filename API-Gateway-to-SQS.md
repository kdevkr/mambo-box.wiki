> [Integrate Amazon API Gateway with Amazon SQS to handle asynchronous REST APIs](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/integrate-amazon-api-gateway-with-amazon-sqs-to-handle-asynchronous-rest-apis.html)
> [REST API를 Amazon SQS와 통합하고 일반적인 오류를 해결하려면 어떻게 해야 하나요?](https://repost.aws/ko/knowledge-center/api-gateway-rest-api-sqs-errors)

- Amazon API Gateway는 REST 또는 WebSocket Endpoint를 만들 수 있는 서비스
- AWS Lambda 또는 Amazon SQS 와 같은 AWS 서비스 와 통합 기능 지원

## 외부 시스템의 콜백을 API Gateway 로 받아서 SQS 메시지로 전달하기

1. API Gateway 에서 사용할 IAM Role 추가 ([AmazonSQSFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSQSFullAccess.html)를 포함하여도 무방)
2. SQS 대기열의 액세스 정책으로 API Gateway IAM Role을 추가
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
          "arn:aws:iam::$ACCOUNT_ID:role/apig-sqs-send-msg-policy",
          "arn:aws:iam::$ACCOUNT_ID:root"
        ]
      },
      "Action": "SQS:*",
      "Resource": "arn:aws:sqs:ap-northeast-2:$ACCOUNT_ID:kakao-at-result"
    }
  ]
}
```
3. API 리소스 및 메서드 추가
4. (Optional) 요청 검사기로 본문, 쿼리 문자열 파라미터 및 헤더 검증 설정 (Content-Type 요청 헤더 및 요청 본문 모델 스키마 지정)
5. 통합 요청 설정 시 작업 유형을 경로 재정의 사용 선택 후 경로 재정의를 ACCOUNT_ID/BUCKET_NAME 으로 입력
  - https://sqs.ap-northeast-2.amazonaws.com/$ACCOUNT_ID/kakao-at-result
6. 실행 역할에 1번에서 추가한 API Gateway IAM Role의 ARN 입력
7. URL 요청 헤더 파라미터터에 Content-Type을 'application/x-www-form-urlencoded' 로 매핑
8. 매핑 템플릿의 콘텐츠 유형을 application/json 으로 입력하고 템플릿 본문에 아래와 같이 입력.
```sh
Action=SendMessage&MessageBody=$input.body
```
9. (Optional) 요청 본문에 특수문자가 포함되는 경우 Access Denied 오류가 발생할 수 있으며 $input.body를 $util.urlEncode 로 감싸주어야 한다.
```sh
Action=SendMessage&MessageBody=$util.urlEncode($input.body)
```
10. 메서드 응답에 HTTP 상태 코드 200 추가 후 테스트

```
{
  "SendMessageResponse": {
    "ResponseMetadata": {
      "RequestId": "59bece52-e6be-55c7-8a9b-9137287f78ca"
    },
    "SendMessageResult": {
      "MD5OfMessageAttributes": null,
      "MD5OfMessageBody": "af381f1f7ecc468d444d70bf3bad4e52",
      "MD5OfMessageSystemAttributes": null,
      "MessageId": "ad3388f5-7e81-47a0-bc06-2e250cd25094",
      "SequenceNumber": null
    }
  }
}
```
11. 통합 응답 설정에 매핑 템플릿의 내용을 `{}`로 설정하여 SQS 응답 결과 노출 방지

### 메서드 요청 설정
- Content-Type 또는 요청 본문에 대한 스키마 검증이 필요한 경우

### 통합 요청 설정

- AWS 서비스 : Simple Queue Service (SQS)
- HTTP 메서드 : POST
- 작업 유형 : 경로 재정의 사용
- 경로 재정의 : account_id/sqs_queue_name
- 실행 역할 : SQS 권한을 가지는 IAM Role의 ARN
- URL 요청 헤더 파라미터 : Content-Type 을 'application/x-www-form-urlencoded' 로 매핑
- 매핑 템플릿 : application/json 에 대해 `Action=SendMessage&MessageBody=$util.urlEncode($input.body)`로 입력

#### UnknownOperationException

```
Thu Sep 19 09:44:10 UTC 2024 : Received response. Status: 404, Integration latency: 2 ms
Thu Sep 19 09:44:10 UTC 2024 : Endpoint response body before transformations: <UnknownOperationException/>
```

- 통합 요청 설정에서 HTTP 헤더의 Content-Type을 application/x-www-form-urlencoded 로 설정하지 않는 경우
- 매핑 템플릿에 Action=SendMessage 를 포함하지 않는 경우

#### AccessDenied

```
{"Error":{"Code":"AccessDenied","Message":"Access to the resource https://sqs.ap-northeast-2.amazonaws.com/xxxxxxxx/kakao-at-result is denied.","Type":"Sender"},"RequestId":"aba6b507-a4c5-512c-a55f-ea625778d5ff"}
```

- 실행 역할의 IAM Role 이 SQS 대기열에 대한 권한을 가지고 있지 않은 경우
- 요청 본문에 특수 문자가 포함되어있는 경우


### 통합 응답 설정
통합 응답을 설정하지 않는 경우 SQS의 응답 메시지가 메서드 응답 본문으로 자동으로 설정된다.

- 매핑 템플릿 : application/json 에 대해 `{}` 으로 입력

## Nginx 에서 API Gateway 로 트래픽 복제 시 오류
```sh
no resolver defined to resolve xxxxxx.execute-api.ap-northeast-2.amazonaws.com
xxxxxx.execute-api.ap-northeast-2.amazonaws.com could not be resolved (110: Operation timed out) while sending to client
```

API Gateway의 커스텀 도메인으로 이관하기 이전에 기존에 푸시 결과를 받던 Nginx 에서 API Gateway 엔드포인트로 트래픽을 복제하려는 경우 내부 DNS 가 아닌 클라우드플레어 또는 구글 DNS로 지정하면 해결 가능.

```conf
location = /mirror_api_gw {
  internal;
  resolver 1.1.1.1 8.8.8.8 valid=10s;
  proxy_pass https://xxxxxx.execute-api.ap-northeast-2.amazonaws.com/dev$request_uri;
}
```

## 참고 이미지
![image](https://github.com/user-attachments/assets/49ed4071-f722-4501-b340-02a6ba1910a5)
![image](https://github.com/user-attachments/assets/92aa8186-e8e8-4415-9d5f-d783e274eece)
![image](https://github.com/user-attachments/assets/0ae3a694-86bf-44eb-a772-5771fac031e5)
![image](https://github.com/user-attachments/assets/97846cd1-6a6c-4ec6-93fb-a6a60b8859b5)
![image](https://github.com/user-attachments/assets/14031d93-802d-4bbd-b550-7cabe28bb5d3)
![image](https://github.com/user-attachments/assets/2c1b4221-71a6-47ce-a29d-fb195c768a71)

