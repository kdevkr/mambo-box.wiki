- VPP, Virtual Power Plant
- DSO, Distribution System Operator
- **DSO-MD, Distribution System Operator-Market & Dispatch**
- Flexible Resources: ESS, PV, DR, V2G...

NWAs (Non-Wires Alternatives, 비증설대안)

VPP 플랫폼 요구 기능
- 전력 수요를 예측하기 위한 시간 단위 부하 예측 기능
- 제어 가능 DR 자원을 위한 OpenADR 프로토콜
- ISO 연계를 위한 ion, AIN Alpha, IEC 62056 프로토콜 지원
- DSO 연계를 위한 RestAPI, RTU Modbus, MQTT 등 통신 프로토콜 지원

## 전일 시장 관제

VPP 플랫폼에서 전력 거래 하루 전(D-1)에 입찰 또는 발전 계획을 전력 시장에 제출하기 전에 DSO 플랫폼에 사전 검토를 받음. DSO 플랫폼은 10분 이내에 검토 결과를 전달하고 배전 계획에 제약이 있다면 시간 단위 발전 계획을 재수정해서 다시 입찰하거나 중단해야함.

## 실시간 관제

전력망 이상 발생(배전망 과부화 또는 과발전, 주파수 등) 시 배전 계통에 존재하는 제어 가능한 유연자원(지역 유연자원 서비스)에 1분 급전(Dispatch) 지시로 출력을 조정. VPP 플랫폼은 급전 지시가 발생하면 즉시 유연자원의 출력을 제어해야함.