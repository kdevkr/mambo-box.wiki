> Integrate Amazon API Gateway with Amazon SQS to handle asynchronous REST APIs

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