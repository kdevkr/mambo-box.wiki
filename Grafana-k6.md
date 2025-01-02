https://k6.io/

- 부하 테스트 도구
- 설치 및 시나리오 작성 쉬움
- 조직 차원에서 JMeter 또는 nGrinder를 사용하지 않는 경우
- [Web Dashboard](https://grafana.com/docs/k6/latest/results-output/web-dashboard/)로 시각화 HTML 파일 생성

```sh
# brew install k6 or choco install k6
k6 run script.js --out 'web-dashboard=open=true&export=report.html'
```

__국내 레퍼런스__
- [월급쟁이부자들의 부하테스트를 위한 k6 도입기](https://weolbu.medium.com/%EC%9B%94%EA%B8%89%EC%9F%81%EC%9D%B4%EB%B6%80%EC%9E%90%EB%93%A4%EC%9D%98-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%A5%BC-%EC%9C%84%ED%95%9C-k6-%EB%8F%84%EC%9E%85%EA%B8%B0-d7c82e7fe65f)
- [EKS 성능테스트 따라 해보기](https://www.lgcns.com/blog/cns-tech/aws-ambassador/59597/)
- [카카오페이 성능 테스트 존을 소개합니다.](https://tech.kakaopay.com/post/perftest_zone/)