AWS Elastic Load Balancer는 주로 AlB와 NLB를 사용하게 된다. AWS ELB를 활용하면서 자주 경험하게 되는 실수는 다음과 같다.

#### ELB 유형에 따른 퍼블릭/프라이빗 서브넷 설정
AWS 콘솔에서는 Internet-facing 인 로드밸런서에서 인터넷과 통신이 가능한 퍼블릭 서브넷을 보여주고 선택해주지 않는다. 반대로, internal 인 로드밸런서에서도 퍼블릭 서브넷이 선택할 수 있는 목록으로 나타난다.

#### ELB 상태 체크 유예 기간
Health Check Grace Period 설정으로 ECS에서 태스크에 대한 헬스체크 수행을 애플리케이션이 구동되는데 소요되는 시간을 포함하여 기다릴 수 있다. 

#### NLB to ALB 구성
NLB 트래픽을 ALB로 전달하는 것은 가능하지만 ALB 간 트래픽을 전달하는 구조는 불가능하다. Internet-facing 유형의 ALB 두고 ECS 서비스의 ALB로 전달하지 못한다는 말이다.