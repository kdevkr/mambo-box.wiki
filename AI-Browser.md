## [playwright-cli](https://playwright.dev/agent-cli/introduction)

```sh
❯ npm install -g @playwright/cli@latest

❯ playwright-cli -v
0.1.14

# npx skills add https://github.com/microsoft/playwright-cli --skill playwright-cli
❯ playwright-cli install --skills
```

## [agent-browser](https://agent-browser.dev/)

```sh
❯ npm install -g agent-browser

❯ agent-browser -V
agent-browser 0.32.3

❯ agent-browser install
Installing Chrome...
  Downloading Chrome 151.0.7922.34 for win64
  https://storage.googleapis.com/chrome-for-testing-public/151.0.7922.34/win64/chrome-win64.zip
  192/192 MB (100%)
✓ Chrome 151.0.7922.34 installed successfully
  Location: C:\Users\Mambo\.agent-browser\browsers\chrome-151.0.7922.34

❯ npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser
```

```md
# AI 에이전트 브라우저 도구 선택 지침

AI 코딩 에이전트(Claude Code, Codex, Cursor 등)가 브라우저 작업을 할 때 용도에 맞는 도구를 고르게 하는 지침이다. `CLAUDE.md`나 `AGENTS.md`에 넣어 쓴다. 이 지침은 개별 스킬 설명보다 우선하고, 사용자가 도구를 직접 지정하면 그 도구를 쓴다.

## 도구 분류

| 분류 | 설명 | 예 |
|---|---|---|
| 내장 브라우저 | 에이전트 앱에 들어 있는 격리된 브라우저 | Claude Code 브라우저 패널, Codex 앱 내장 브라우저 |
| 실제 Chrome 연동 | 사용자 Chrome의 로그인·쿠키를 그대로 쓰는 확장 | Claude in Chrome, Codex Chrome 플러그인 |
| 에이전트 전용 브라우저 | 로그인 상태를 가져오되 에이전트별 격리 공간을 주는 브라우저 | ego-lite |
| 자동화 CLI | 헤드리스로 동작하는 명령줄 브라우저 도구 | `playwright-cli`, `agent-browser` |
| 분석 도구 | DevTools 프로토콜 기반 디버깅·성능 분석 | `chrome-devtools` MCP |
| 테스트 러너 | 탐색 결과를 테스트 코드로 남기는 도구 | `e2e`, Playwright Test |
| 부하 테스트 | 동시 접속·부하 측정 | `k6` |

## 기본값

- 일반 웹 검색, 문서·페이지 읽기: 내장 브라우저
- 그 외 브라우저 작업: `playwright-cli`, 로그인이 필요하면 실제 Chrome 연동
- 서브에이전트 병렬 작업: `agent-browser`, 로그인이 필요하면 에이전트 전용 브라우저
- 테스트 자동화: `e2e`
- 상세 분석 (디버깅, 성능, 메모리): `chrome-devtools`
- 부하 테스트: `k6`

## 용도별 1순위

| 용도 | 도구 | 대안 |
|---|---|---|
| 웹 검색, 문서·페이지 읽기 | 내장 브라우저 | 웹 검색·fetch 도구 |
| dev 서버 화면 확인, 폼·클릭 조작 | `playwright-cli` | 내장 브라우저 |
| 로그인이 필요한 사이트 | 실제 Chrome 연동 | 에이전트 전용 브라우저 |
| 서브에이전트 병렬 작업 (로그인 필요) | 에이전트 전용 브라우저 | - |
| 서브에이전트 병렬 작업 (로그인 불필요) | `agent-browser` | 에이전트 전용 브라우저 |
| 콘솔 에러, 네트워크, CSS 디버깅 | `chrome-devtools` | `playwright-cli` |
| 성능 트레이스, Lighthouse, 메모리 누수 | `chrome-devtools` | - |
| Electron 앱 | `agent-browser` | - |
| 테스트 자동화, 회귀 테스트 작성 | `e2e` | Playwright Test (기존 Playwright 프로젝트) |
| 반복 실행할 스크래핑·자동화 스크립트 | Playwright 스크립트 | `playwright-cli` |
| 모바일 뷰포트 확인 | `playwright-cli` | `chrome-devtools` |
| 부하·동시 접속 테스트 | `k6` | - |

## 규칙

1. 애매하면 `playwright-cli`를 쓴다. 웹 검색만 내장 브라우저.
2. 사용자 실제 계정을 쓰는 도구(실제 Chrome 연동, 에이전트 전용 브라우저)는 로그인이 꼭 필요할 때만 쓴다.
3. 서브에이전트에서는 `agent-browser`나 에이전트 전용 브라우저만 쓰고, 에이전트마다 별도 세션을 연다. 내장 브라우저와 실제 Chrome 연동은 쓰지 않는다.
4. 설치되지 않은 도구는 설치 여부를 사용자에게 먼저 묻는다.
5. 결과물이 테스트·스크립트면 대화형 도구로는 확인만 하고, 최종 산출물은 프로젝트의 테스트 프레임워크 코드로 남긴다.
6. 연결 실패나 미설치로 1순위를 못 쓰면 대안으로 넘어가고, 그 사실을 한 줄로 알린다.

## 설치

```bash
npm i -g @playwright/cli@latest agent-browser
agent-browser install
```

- `chrome-devtools`: MCP 서버로 `npx chrome-devtools-mcp@latest` 등록
- `k6`: https://k6.io/docs/get-started/installation/
- ego-lite: https://github.com/citrolabs/ego-lite (Windows, macOS)
```
