```sh
Failed to connect to your instance
Error establishing SSH connection to your instance. Try again later.
```

ECS 클러스터의 오토스케일링 그룹으로 실행된 EC2 인스턴스에 인스턴스 연결 엔드포인트로 연결할 수 없었다.

[Install EC2 Instance Connect on your EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html)

- Amazon ECS-optimized AMI 는 ec2-instance-connect 설치가 가능
- Amazon ECS-optimized AMI (al2023-ami-ecs-hvm-2023.0.20241031-kernel-6.1-arm64) 에는 기본적으로 설치되어있지 않다.

```sh
sudo yum search ec2-instance-connect
Last metadata expiration check: 6:09:37 ago on Wed Nov  6 07:27:52 2024.
=================================================================================== Name Exactly Matched: ec2-instance-connect ===================================================================================
ec2-instance-connect.noarch : EC2 instance scripting and configuration for EC2 Instance Connect
================================================================================== Name & Summary Matched: ec2-instance-connect ==================================================================================
ec2-instance-connect-selinux.noarch : SELinux policies for ec2-instance-connect

sudo yum install ec2-instance-connect -y
sudo cat /etc/ssh/sshd_config | grep ec2-instance-connect
```

- https://github.com/aws/containers-roadmap/issues/1300
- https://github.com/aws/amazon-ecs-ami/issues/170#issuecomment-1830517333