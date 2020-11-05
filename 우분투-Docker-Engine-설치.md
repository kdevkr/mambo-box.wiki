## 도커 엔진을 다운받기 위한 저장소 추가

```zsh
> sudo apt-get update -y && sudo apt-get install -y \
apt-transport-https \
ca-certificates \
curl \
gnupg-agent \
software-properties-common

> curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
OK

> sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

## 도커 엔진 설치
```zsh
> sudo apt-get update -y && sudo apt-get install -y \
docker-ce \
docker-ce-cli \
containerd.io

# 현재 사용자를 도커 사용자 그룹에 추가
> sudo usermod -aG docker $USER
```

## 도커 컴포즈 설치
```zsh
> sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
> sudo chmod +x /usr/local/bin/docker-compose
> docker-compose version
docker-compose version 1.27.4, build 40524192
docker-py version: 4.3.1
CPython version: 3.7.7
OpenSSL version: OpenSSL 1.1.0l  10 Sep 2019
```