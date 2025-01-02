https://k6.io/

- 부하 테스트 도구
- 설치 및 시나리오 작성 쉬움
- 조직 차원에서 JMeter 또는 nGrinder를 사용하지 않는 경우
- [Web Dashboard](https://grafana.com/docs/k6/latest/results-output/web-dashboard/)로 시각화 HTML 파일 생성

```sh
k6 run script.js --out 'web-dashboard=open=true&export=report.html'
```