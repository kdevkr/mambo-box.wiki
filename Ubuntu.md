

## 카카오 우분투 저장소
국내에서 우분투의 기본 리파지토리(http://kr.archive.ubuntu.com)의 속도가 느리다고 판단되는 경우 카카오 미러로 변경한다.

```sh
# http://mirror.kakao.com/
sudo cp /etc/apt/sources.list /etc/apt/sources.list.orig
sudo sed -i 's/kr.archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
sudo apt-get update -y
```

## Neofetch 설치

### Preveiw
```bash
> neofetch
            .-/+oossssoo+/-.               mambo@desktop
        `:+ssssssssssssssssss+:`           -------------
      -+ssssssssssssssssssyyssss+-         OS: Ubuntu 18.04.5 LTS x86_64
    .ossssssssssssssssssdMMMNysssso.       Kernel: 5.4.0-51-generic
   /ssssssssssshdmmNNmmyNMMMMhssssss/      Uptime: 6 days, 21 hours, 26 mins
  +ssssssssshmydMMMMMMMNddddyssssssss+     Packages: 1761
 /sssssssshNMMMyhhyyyyhmNMMMNhssssssss/    Shell: zsh 5.4.2
.ssssssssdMMMNhsssssssssshNMMMdssssssss.   Terminal: /dev/pts/0
+sssshhhyNMMNyssssssssssssyNMMMysssssss+   CPU: Intel i3-4160 (4) @ 3.600GHz
ossyNMMMNyMMhsssssssssssssshmmmhssssssso   GPU: NVIDIA GeForce GTX 750
ossyNMMMNyMMhsssssssssssssshmmmhssssssso   Memory: 1126MiB / 7901MiB
+sssshhhyNMMNyssssssssssssyNMMMysssssss+
.ssssssssdMMMNhsssssssssshNMMMdssssssss.
 /sssssssshNMMMyhhyyyyhdNMMMNhssssssss/
  +sssssssssdmydMMMMMMMMddddyssssssss+
   /ssssssssssshdmNNNNmyNMMMMhssssss/
    .ossssssssssssssssssdMMMNysssso.
      -+sssssssssssssssssyyyssss+-
        `:+ssssssssssssssssss+:`
            .-/+oossssoo+/-.
```

### Neofetch 명령어 도구 설치
```bash
> sudo apt-get update -y && sudo apt-get install -y neofetch
패키지 목록을 읽는 중입니다... 완료
패키지 목록을 읽는 중입니다... 완료
의존성 트리를 만드는 중입니다
상태 정보를 읽는 중입니다... 완료
다음 새 패키지를 설치할 것입니다:
  neofetch
0개 업그레이드, 1개 새로 설치, 0개 제거 및 2개 업그레이드 안 함.
74.8 k바이트 아카이브를 받아야 합니다.
이 작업 후 365 k바이트의 디스크 공간을 더 사용하게 됩니다.
받기:1 http://mirror.kakao.com/ubuntu bionic/universe amd64 neofetch all 3.4.0-1 [74.8 kB]
내려받기 74.8 k바이트, 소요시간 0초 (919 k바이트/초)
Selecting previously unselected package neofetch.
(데이터베이스 읽는중 ...현재 173105개의 파일과 디렉터리가 설치되어 있습니다.)
Preparing to unpack .../neofetch_3.4.0-1_all.deb ...
Unpacking neofetch (3.4.0-1) ...
neofetch (3.4.0-1) 설정하는 중입니다 ...
Processing triggers for man-db (2.8.3-2ubuntu0.1) ...
```

## OpenJDK 11 설치

### Default
```zsh
> sudo apt-get install openjdk-11-jdk
패키지 목록을 읽는 중입니다... 완료
의존성 트리를 만드는 중입니다
상태 정보를 읽는 중입니다... 완료
다음 패키지가 자동으로 설치되었지만 더 이상 필요하지 않습니다:
  linux-hwe-5.4-headers-5.4.0-42
Use 'sudo apt autoremove' to remove it.
다음의 추가 패키지가 설치될 것입니다 :
  ca-certificates-java fonts-dejavu-extra java-common libatk-wrapper-java libatk-wrapper-java-jni libgif7 libice-dev
  libpthread-stubs0-dev libsm-dev libx11-dev libx11-doc libxau-dev libxcb1-dev libxdmcp-dev libxt-dev
  openjdk-11-jdk-headless openjdk-11-jre openjdk-11-jre-headless x11proto-core-dev x11proto-dev xorg-sgml-doctools
  xtrans-dev
제안하는 패키지:
  default-jre libice-doc libsm-doc libxcb-doc libxt-doc openjdk-11-demo openjdk-11-source visualvm
  fonts-ipafont-gothic fonts-ipafont-mincho fonts-wqy-microhei | fonts-wqy-zenhei
다음 새 패키지를 설치할 것입니다:
  ca-certificates-java fonts-dejavu-extra java-common libatk-wrapper-java libatk-wrapper-java-jni libgif7 libice-dev
  libpthread-stubs0-dev libsm-dev libx11-dev libx11-doc libxau-dev libxcb1-dev libxdmcp-dev libxt-dev openjdk-11-jdk
  openjdk-11-jdk-headless openjdk-11-jre openjdk-11-jre-headless x11proto-core-dev x11proto-dev xorg-sgml-doctools
  xtrans-dev
0개 업그레이드, 23개 새로 설치, 0개 제거 및 2개 업그레이드 안 함.
239 M바이트 아카이브를 받아야 합니다.
이 작업 후 401 M바이트의 디스크 공간을 더 사용하게 됩니다.
계속 하시겠습니까? [Y/n] y
...
done.

> java --version
openjdk 11.0.8 2020-07-14
OpenJDK Runtime Environment (build 11.0.8+10-post-Ubuntu-0ubuntu118.04.1)
OpenJDK 64-Bit Server VM (build 11.0.8+10-post-Ubuntu-0ubuntu118.04.1, mixed mode, sharing)
```

### Jabba : Java Version Manager

```bash
> curl -sL https://github.com/shyiko/jabba/raw/master/install.sh | bash && . ~/.jabba/jabba.sh

> jabba ls-remote | grep openjdk@1.11
openjdk@1.11.0
openjdk@1.11.0-2
openjdk@1.11.0-1

> jabba install openjdk@1.11.0-2
Downloading openjdk@1.11.0-2 (https://download.java.net/java/GA/jdk11/9/GPL/openjdk-11.0.2_linux-x64_bin.tar.gz)
187513052/187513052
Extracting /tmp/jabba-d-812876600 to /home/mambo/.jabba/jdk/openjdk@1.11.0-2

> jabba use openjdk@1.11.0-2
> java --version
openjdk 11.0.2 2019-01-15
OpenJDK Runtime Environment 18.9 (build 11.0.2+9)
OpenJDK 64-Bit Server VM 18.9 (build 11.0.2+9, mixed mode)

> jabba alias default openjdk@1.11.0-2
> jabba which openjdk@1.11.0-2
/home/mambo/.jabba/jdk/openjdk@1.11.0-2
```

## ZSH 설치
### 1. Powerline 폰트 및 ZSH 설치
```bash
sudo apt-get install fonts-powerline
sudo apt-get install zsh

echo 'export PATH="/home/linuxbrew/.linuxbrew/bin:$PATH"' >>~/.zshrc
echo 'export MANPATH="/home/linuxbrew/.linuxbrew/share/man:$MANPATH"' >>~/.zshrc
echo 'export INFOPATH="/home/linuxbrew/.linuxbrew/share/info:$INFOPATH"' >>~/.zshrc

chsh -s $(which zsh)

# 터미널 재시작 후 진행
$ echo $SHELL  
/usr/bin/zsh
```

### 2. OH MY ZSH 및 [powerlevel10k](https://github.com/romkatv/powerlevel10k) 테마 설치
> https://github.com/ohmyzsh/ohmyzsh  
> https://github.com/romkatv/powerlevel10k  

```zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git $ZSH_CUSTOM/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-completions $ZSH_CUSTOM/plugins/zsh-completions
git clone https://github.com/romkatv/powerlevel10k.git $ZSH_CUSTOM/themes/powerlevel10k

vi ~/.zshrc
plugins=( git zsh-syntax-highlighting zsh-autosuggestions zsh-completions )
ZSH_THEME="powerlevel10k/powerlevel10k"
```

### Gnome Terminal 컬러 스키마 적용
> https://github.com/Mayccoll/Gogh
```zsh
sudo apt-get install dconf-cli uuid-runtime
bash -c  "$(wget -qO- https://git.io/vQgMr)"
Enter OPTION(S) : 158

Theme: Solarized Dark
•••••••• ••••••••
```