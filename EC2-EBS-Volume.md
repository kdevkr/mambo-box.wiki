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