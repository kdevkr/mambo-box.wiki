```sh
# 볼륨 정보
$ sudo lsblk

$ sudo blkid
/dev/nvme2n1:  UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  TYPE="xfs"

# 볼륨 마운트 정보
$ cat /etc/fstab
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /data  xfs  defaults,nofail 0 2

# 볼륨 유형 확인
$ sudo df -Th
/dev/nvme2n1  xfs  500G  346G  155G  70%  /data

# xfs 유형의 볼륨인 경우
$ sudo xfs_growfs -d /data
```

- [Make an Amazon EBS volume available for use](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-using-volumes.html)
- [Extend the file system after resizing an Amazon EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)

## EC2 서버의 디스크 볼륨을 자동으로 관리하기

EC2 내에서 시계열 데이터베이스를 직접 설치하여 운용하는 경우 EC2 서버에 연결한 EBS 볼륨에 대한 크기 관리가 필요할 수 있다. 다만, EC2에 연결하는 EBS 볼륨에 대한 크기를 웹 콘솔에서  조절하더라도 실제로 EC2의 리눅스에서 사용하는 볼륨의 크기는 자동으로 늘어나지 않는다. xfs 유형의 볼륨인 경우 xfs_growfs 명령어를 수행하여야만 한다. 디스크 볼륨 사용량을 모니터링하면서 자동으로 볼륨의 크기를 조절하고 늘리려면 어떻게 해야할까?

## EBS 볼륨 주의사항

- 볼륨을 수정하고 6시간 이내 또는 Optimizing 상태인 경우 볼륨 수정 불가
- Nitro 시스템에서 io2 유형을 사용하는 경우 64TB 까지 지원
