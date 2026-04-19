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

### /re/re0202_list.do
- NEEDLE_TYPE(MONTH, NEEDLE)
- SELECT_MONTH
- selectType

### /rs/rs0201_chart.do

### /rs/rs0204_chart.do

### /cc/cc0201Info.do