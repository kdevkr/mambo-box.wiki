```sh
docker.withRegistry('https://xxxxx.dkr.ecr.ap-northeast2.amazonaws.com', 'ecr:ap-northeast2:aws_credential_id') {}

ERROR: could not find credentials matching ecr:ap-northeast2:aws_credential_id
```

- AWS Credential 플러그인이 설치되어있는 상태
- EC2InstanceProfileForImageBuilderECRContainerBuilds 정책을 가진 젠킨스용 IAM 사용자의 크레덴셜을 추가한 상태