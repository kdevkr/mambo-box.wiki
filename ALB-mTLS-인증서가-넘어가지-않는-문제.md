- 2023년 11월 26일 ALB의 상호 TLS 패스스루 모드 옵션을 지원함
- ALB 에서 백엔드로 인증서를 넘기는 경우 x-Amzn-Mtls-Clientcert 헤더에 URL Encoded PEM Format으로 변환해서 넣어줌
- 단, URL Encoding 시 `+=/` 3개의 문자는 그대로 유지하는 특이함을 가짐; 이로 인해 URLDecoder로 decode 시 올바르지 않음

#### 관련 링크
- https://stackoverflow.com/questions/42027582/application-load-balancer-elbv2-ssl-pass-through
- https://stackoverflow.com/questions/41595693/aws-ec2-application-load-balancer-two-way-ssl
- https://aws.amazon.com/ko/blogs/korea/mutual-authentication-for-application-load-balancer-to-reliably-verify-certificate-based-client-identities/
- https://aws.amazon.com/ko/about-aws/whats-new/2023/11/application-load-balancer-authenticate-x509-certificate-based-identities/
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html


