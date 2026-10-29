> https://thinkrail.ai/ — ThinkRail is the agentic IDE built around the pi coding agent

Pi 기반 에이전틱 IDE

- 한국어 공식 미지원 ㅡ [en.json](https://github.com/JetBrains/thinkrail/blob/main/packages/locales/en.json) 를 번역
- [git-worktree](https://git-scm.com/docs/git-worktree) 기반 작업 공간
- Claude Code, ChatGPT 구독 지원 (Antigravity 미지원)
- Nerd Font 미설치

#### 한국어 설치

```text
이 PC에 설치된 ThinkRail에 한국어 UI 로케일을 추가해 줘.

대상 폴더:
%USERPROFILE%\.thinkrail\locales
- 실제 현재 사용자의 홈 경로로 확장해서 사용해.
- PowerShell에서는 Join-Path $env:USERPROFILE '.thinkrail\locales'로 구할 수 있어.
- ThinkRail이 별도의 데이터 폴더를 사용한다면 실제 설정과 로케일 로더를 확인해 그 위치를 사용해.

작업 방법:
1. 설치된 ThinkRail의 로케일 로더와 영어 원문 카탈로그를 찾아 실제 파일 형식과 검증 규칙을 확인해.
   - 설치 위치는 보통 %LOCALAPPDATA%\ai.thinkrail.app 아래야.
   - 버전이나 번들 파일명은 하드코딩하지 말고 현재 설치본에서 찾아.
   - 영어 원문이 별도 JSON으로 없으면 앱 번들에 포함된 카탈로그를 추출해.
   - 번들 전체를 실행하지 말고 필요한 데이터만 안전하게 추출해.
   - 앱을 찾지 못하면 임의의 위치를 수정하지 말고 설치 경로를 물어봐.

2. 영어 카탈로그의 모든 UI 문자열을 자연스러운 한국어로 번역해.
   - 출력 파일: 대상 폴더 안의 ko.json
   - 폴더가 없으면 만들어.
   - 기존 ko.json이 있으면 먼저 백업하고 기존 번역을 최대한 보존해.
   - 키 이름은 바꾸지 마.
   - {{name}}, {{count}} 등의 치환 변수와 <0>...</0> 같은 서식 태그를 그대로 유지해.
   - 명령, 경로, URL, 코드, 제품명은 번역하지 마.
   - 버튼과 메뉴는 간결하게, 설명은 “~합니다”, “~하세요” 문체로 작성해.
   - 용어를 일관되게 써:
     workspace=워크스페이스, project=프로젝트, chat=채팅,
     spec=스펙, plan=계획, branch=브랜치, commit=커밋,
     skill=스킬, agent=에이전트, tool=도구, permission=권한.
   - 사용자 동의 없이 외부 번역 API로 문자열을 전송하지 마.

3. 임시 파일에서 검증한 뒤 최종 ko.json을 저장해.
   - UTF-8 JSON으로 저장하고 앱이 요구하는 구조를 따라.
   - 중복 키, 누락 키, 불필요한 키, 빈 값, 문자열이 아닌 값을 검사해.
   - 치환 변수와 서식 태그가 원문과 일치하는지 검사해.
   - 가능하면 설치된 앱의 로케일 검증 함수를 사용해.
   - 검증에서 거부되는 문자열이 있으면 고친 뒤 다시 확인해.
   - 제품명이나 변수만 있는 문자열 외에 번역되지 않은 영어 문장이 없는지 확인해.

작업 범위:
- 한국어 로케일 파일만 추가하거나 갱신해.
- 앱 설치 파일, 터미널 글꼴, 프로젝트 저장소는 수정하지 마.
- 현재 언어 설정은 임의로 변경하지 마.
- 앱을 강제 종료하지 마.

완료 후 알려 줄 것:
- 실제 저장한 파일 경로와 번역한 키 개수
- 검증 방법과 결과
- 백업 파일 경로(기존 파일이 있었을 때)
- ThinkRail의 Settings → Language에서 한국어를 선택하는 방법
- 실제 앱 화면에서 확인하지 못했다면 그 사실을 명확히 적어.
```

<img width="455" height="246" alt="image" src="https://github.com/user-attachments/assets/40b1b09a-e8a8-47a6-b851-94e3f240180e" />
