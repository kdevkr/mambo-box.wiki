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
3. (Optinal) 요청 본문에 특수문자가 포함되는 경우 Access Denied 오류가 발생할 수 있으며 $input.body를 $util.urlEncode 로 감싸주어야 한다.
```sh
Action=SendMessage&MessageBody=$util.urlEncode($input.body)
```