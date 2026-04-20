# https://pp.kepco.co.kr/ 파워플래너 분석

## 기본
### /auth/getAmigo.do
- useAmigoYn (AMI 설치 고객)

### /auth/usercustno_list.do
- 사용자 고객번호 목록
- CUSTNO (한전고객번호)
- CNTR_KND_CD (계약 종류 코드)
- MAIN_CUST_YN (대표 고객번호 여부)

### /ess/essCust.do
- CUSTNO (usercustno_list.do 의 CUSTNO)
- ESS 설치 요금혜택 고객 여

### /auth/touCustCheck.do
TOU 요금제 고객 여부

## 스마트 뷰
### /rm/getRM0201.do
- TOU: false (Time of use)

## 전기사용량

### /rs/rs0201_list.do
- SELECT_DT
- TIME_TYPE(1)
- selectType(all)

### /rs/rs0201_chart.do
- 시간대별 (사용량,CO2...) 차트

### /re/re0202_list.do
- NEEDLE_TYPE(MONTH, NEEDLE)
- SELECT_MONTH
- selectType(all)

### /rs/rs0202_chart.do
- 일별 (사용량,CO2...) 차트

### /rs/rs0204_chart.do

### /re/re0202_list.do
- 예상요금
- SEL_METER_ID
- BASE_BILL_UCOST
- CNTR_PWR
- ENV_UCOST
- FUL_UCOST
- F_AP_QT_ALL_SUM (전력량)
- KWH_BILL_ALL_SUM (전력량 요금)

 
### /cc/cc0201Info.do
- 월별 청구요금
- year

### /cc/cc0203_data.do
- 월별 청구요금 상세
- BILL_YM
- BASE_BILL (기본요금)
- KWHBILL (전력량요금)
- BILL (전기요금)
- REQ_AMT (청구금액)
- LLOAD_USEKWH_BILL (경부하요금)
- MAXLOAD_USEKWH_BILL (최대부하요금)
- MLOAD_USEKWH_BILL (중부하요금)

### /mb/mb0201_list.do
- 월별 사용량 및 요금
- BASE_BILL (기본요금)
- F_AP_QT (사용량)
- KWHBILL (사용량요금)
- REQ_AMT (전기요금)
- WHM_LLOAD_USEKWH (경부하 사용량)
- WHM_MAXLOAD_USEKWH (최대부하 사용량)
- WHM_MLOAD_USEKWH (중간부하 사용량)





