#### in docker container
```sh
Received an UnknownHostException when attempting to interact with a service. 
See cause for the exact endpoint that is failing to resolve. If this is happening on an endpoint that previously worked,
there may be a network connectivity issue or your DNS cache could be storing endpoints for too long.
```

#### in dockerd
```sh
Oct 30 01:26:50 macbuntu1 dockerd[2293083]: 
time="2024-10-30T01:26:50.149170567Z" 
level=error 
msg="[resolver] failed to query external DNS server" 
client-addr="udp:[127.0.0.1:46432](http://127.0.0.1:46432/)" 
dns-server="udp:[127.0.0.53:53](http://127.0.0.53:53/)" 
error="read udp 127.0.0.1:46432->[127.0.0.53:53](http://127.0.0.53:53/): i/o timeout" 
question=";[sentry.xxx.com](http://sentry.xxx.com/).\tIN\t A"
```

- 개발자가 DNS에 대해 어디까지 알아야할까?
- 위 오류 메시지는 왜 발생했을까? (사내에서 구글 클라우드에 60GB 용량의 문서를 업/다운로드 했다?...)