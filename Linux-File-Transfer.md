리눅스 시스템에서의 파일 전송(업로드 및 다운로드).

## SCP (using SSH)
배스천 호스트로 SSH 접속 후 다른 호스트로 파일을 전달해야할 때 SCP 명령어를 사용할 수 있다.

- [How To Use The scp Command to Copy a File From Remote to Local](https://www.youtube.com/watch?v=q2OHvlr081s)
- [SCP Linux – Securely Copy Files Using SCP examples](https://haydenjames.io/linux-securely-copy-files-using-scp/)
- [Linux SCP Command Explained: Securely Copy & Transfer Files {13 Examples}](https://phoenixnap.com/kb/linux-scp-command)

## SFTP (using FTP)
외부 호스트에서 배스천 호스트로 파일을 전달하기 위해서 SFTP 서버 및 사용자를 발급하는 경우에 사용할 수 있다. (SFTP도 22번 포트를 사용)

- [How To Use SFTP to Securely Transfer Files with a Remote Server](https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server)
- [Multiple SSH-Facilitated Secure File Transfer Options](https://www.vandyke.com/products/securecrt/ssh_file_transfer.html)

> 명령어 기반 보다는 [Cyberduck](https://cyberduck.io/)와 같은 귀여운 SFTP 클라이언트를 사용하고 있음.

## Z Modem Transfer
사내에서는 SecureCRT를 사용중이므로 [Z Modem](https://documentation.help/SecureCRT/Overview_of_ZModem.htm)을 지원하는 리눅스 시스템이라면 lrzsz를 사용해서 간단하게 파일 전송을 할 수 있다.

```shell
# sudo yum install lrzsz -y
# sudo apt-get install lrzsz -y
```


