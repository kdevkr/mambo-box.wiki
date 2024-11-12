> https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/AvailableIpPerENI.html

EC2 용량 공급자를 사용하는 ECS 클러스터의 서비스에서 awsvpc 네트워크 모드를 사용하는 경우 인스턴스 유형에 따라 최대 네트워크 인터페이스에 대한 개수 제한이 있으므로 확인하여야 한다. 이때, ECS 서비스 계정 설정에서 [awsvpcTrunking 옵션을 활성화](https://docs.aws.amazon.com/ko_kr/AmazonECS/latest/developerguide/task-networking-awsvpc.html)하는 경우 [사용중인 인스턴스에서 ENI에 대한 확장](https://docs.aws.amazon.com/ko_kr/AmazonECS/latest/developerguide/eni-trunking-supported-instance-types.html)을 지원한다.

```sh
aws ec2 describe-instance-types \
    --filters "Name=instance-type,Values=c6g.*" \
    --query "InstanceTypes[].{ \
        Type: InstanceType, \
        MaxENI: NetworkInfo.MaximumNetworkInterfaces, \
        IPv4addr: NetworkInfo.Ipv4AddressesPerInterface}" \
    --output table

----------------------------------------
|         DescribeInstanceTypes        |
+----------+----------+----------------+
| IPv4addr | MaxENI   |     Type       |
+----------+----------+----------------+
|  50      |  15      |  c6g.16xlarge  |
|  10      |  3       |  c6g.large     |
|  15      |  4       |  c6g.xlarge    |
|  30      |  8       |  c6g.12xlarge  |
|  4       |  2       |  c6g.medium    |
|  50      |  15      |  c6g.metal     |
|  30      |  8       |  c6g.8xlarge   |
|  30      |  8       |  c6g.4xlarge   |
|  15      |  4       |  c6g.2xlarge   |
+----------+----------+----------------+
```