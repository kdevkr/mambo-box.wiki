스프링 프레임워크에서 제공하는 JavaMailSenderImpl은 MimeMessageHelper를 통해 구성되는 MimeMessage를 통해 이메일을 쉽게 보낼 수 있도록 지원하는 JavaMailSender 인터페이스의 구현체이다. JavaMailSenderImpl를 통해 이메일을 발송하는 경우 고려해야할 부분에 대해서 알아보자.

#### 메일 발송을 위한 SMTP 커넥션 연결
JavaMailSenderImpl은 send 함수를 호출할때마다 SMTP 서버로의 커넥션을 새롭게 맺으며 메일을 모두 발송하고나서 커넥션에 대한 리소스를 해제하도록 구현되어있다. 따라서, 자체적으로 커넥션에 대한 풀을 지원하지 않으므로 SMTP 서버로의 연결 과정에서 시간이 많이 소요된다면 메일을 하나씩 발송하도록 구현하는 경우 메일 발송에 대한 처리 성능이 상당히 저하될 수 있다.

> 예를 들어, 서울(ap-northeast-2) 리전에서 미국 오하이오(us-east-2) 리전의 SMTP 엔드포인트에 연결 시 약 2초의 시간이 소요된다.

#### SMTP 서버 발송 제한량 처리
JavaMailSenderImpl의 커넥션 연결 문제를 보완하기 위해서 다수의 스레드를 사용해 다수의 메일을 병렬로 처리하는 경우 처리 성능은 좋아질 수 있으나 SMTP 서버에서 제한하는 한도에 대한 고려가 필요해질 수 있다. 샌드박스 제한을 해제한 AWS SES의 경우 메일 발송에 대한 처리 한도는 아래와 같다.

- Daily sending quota : 50,000 emails per 24-hour period
- Sending Rate : 14 emails per second

> 일반적으로 Guava 또는 resilience4j-ratelimiter 의 RateLimiter로 초당 발송을 제한하는 로직을 도입할 수 있다.

#### 대량의 메일 발송 동시 처리 시 고려 사항
애플리케이션 서버에서 보내야하는 메일이 많을수록 메일 대기열 큐에 메일이 쌓일 수 있도록 사이즈를 늘려야하고 CPU 및 메모리 사용량에 따라 별도의 메일 발송을 위한 서버를 분리하여 실행하여 담당하게 할 필요가 있다. 또한, SMTP 서버의 메일 발송 지표를 모니터링하고 발송 한도를 증설해야한다. 예기치 못하게 메일 발송 한도를 넘어서는 경우 메일 발송을 수행하지 않도록 제한(Curcit Breaker)하는 로직이 필요하며 메일 발송 실패 시 재시도(Retry)하는 프로세스 도입을 고려해야한다.
