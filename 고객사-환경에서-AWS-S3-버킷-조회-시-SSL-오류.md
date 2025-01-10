```sh
# S3 버킷 조회 권한 확인 시 오류
ubuntu@hostname:/data$ aws s3 ls s3://[bucketname]

SSL validation failed for https://[bucketname].s3.ap-northeast-2.amazonaws.com/?list-type=2&prefix=&delimiter=%2F&encoding-type=url [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate in certificate chain (_ssl.c:1125)

# AWS CLI 버전
ubuntu@hostname:/data$ aws s3 --version

aws-cli/2.4.13 Python/3.8.8 Linux/5.15.0-1026-aws exe/x86_64.ubuntu.20 prompt/off

# SSL 인증서 체인 확인
ubuntu@hostname:/data$ openssl s_client -showcerts -connect [bucketname].s3.ap-northeast-2.amazonaws.com:443

depth=1 C = US, ST = California, L = Sunnyvale, O = Fortinet, OU = Certificate Authority, CN = FGVM4VTM23003261, emailAddress = support@fortinet.com
verify error:num=19;self signed certificate in certificate chain
verify return:1
depth=0 CN = *.s3.ap-northeast-2.amazonaws.com
verify return:1
```

- 고객사는 대기업 S 회사의 계열사로 인프라 보안을 위해 포티넷 솔루션을 사용중인 것으로 보임
- `--no-verifiy-ssl` 커맨드라인 옵션으로 올바르지 않은 CA 인증서 무시 가능
- 프록시의 경우 `--ca-bundle` 옵션 또는 [AWS_CA_BUNDLE](https://docs.aws.amazon.com/cli/v1/userguide/cli-configure-envvars.html#envvars-list-AWS_CA_BUNDLE) 환경변수에 [CA 인증서 파일 지정](https://stackoverflow.com/a/79319144) 필요