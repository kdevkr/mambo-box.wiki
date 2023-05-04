#### curl 명령어 출력이 개행이 되지 않을 때

https://stackoverflow.com/a/14614203  

```shell
vi ~/.curlrc
-w "\n"
```

#### 윈도우 curl 명령어가 올바르지 않을 때

> Microsoft ships curl too  
> curl is also [shipped by Microsoft](https://curl.se/windows/microsoft.html) as part of Windows 10 and 11.

[curl.se/windows/](https://curl.se/windows/)에서 다운받아 설치하더라도 

```powershell
remove-item alias:\curl
```