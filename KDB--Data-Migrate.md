KDB+ 데이터베이스에 저장된 시계열 데이터베이스를 관리해보자.

## 파티션 데이터 CSV 추출

```q
`:/data/mig/2024/10/gw_20241001.csv 0: .h.cd gw

hsym[`:/data/mig/2024/10/gw_20241001.csv] 0: csv 0: meter
```

## 파티션 중복 데이터 제거
```q
gw:{0!(y!0!0#x) upsert x}[gw;3]
```

## 파티션 데이터 삭제

