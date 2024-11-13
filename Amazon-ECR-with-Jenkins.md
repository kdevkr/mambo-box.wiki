```sh
+ aws configure list
/home/jenkins/agent/workspace/sample@tmp/durable-df8ad6d6/script.sh.copy: 4: aws: not found
```

> 컨테이너 기반으로 동작하는 inbound-agent 노드에 awscli 가 설치되어 있지 않음

awscliv2가 설치된 에이전트 이미지를 만들어도 되지만 Amazon ECR 플러그인으로 사용하자.

```sh
docker.withRegistry('https://xxxxx.dkr.ecr.ap-northeast2.amazonaws.com', 'ecr:ap-northeast2:aws_credential_id') {}

ERROR: could not find credentials matching ecr:ap-northeast2:aws_credential_id
```

- [Docker Pipeline](https://plugins.jenkins.io/docker-workflow/) 플러그인 설치 되어있음
- AWS Credential 플러그인 설치 완료
- EC2InstanceProfileForImageBuilderECRContainerBuilds 정책을 가진 젠킨스용 IAM 사용자의 크레덴셜 추가

> 해결 방법 : Amazon ECR 플러그인 설치 필요


