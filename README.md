<img src="./assets/header-light.svg#gh-light-mode-only" width="100%" alt="Backend Developer — 문제의 원인을 찾고, 구조를 바꾸고, 결과를 검증합니다.">
<img src="./assets/header-dark.svg#gh-dark-mode-only" width="100%" alt="Backend Developer — 문제의 원인을 찾고, 구조를 바꾸고, 결과를 검증합니다.">

<br>

## Tech Stack

<code>Java</code> · <code>Spring Boot</code> · <code>Spring Security</code> · <code>JPA</code> · <code>MySQL</code> · <code>Redis</code> · <code>RabbitMQ</code> · <code>React</code> · <code>TypeScript</code> · <code>TanStack Query</code> · <code>Zustand</code>

<br>

## Featured Projects

### FILLIT

<img src="./assets/fillit-logo.svg" height="48" alt="FILLIT 서비스 로고">

**AI 기반 영어 학습 SNS**  
우수 프로젝트 선정 · 6인 팀 · 7주 · 백엔드 개발

Gemini 응답 대기로 WebSocket 연결이 끊기는 문제를 분석하고, 채팅 수신과 AI 응답 생성을 분리했습니다.

- **실시간 처리** — WebSocket으로 메시지를 받고, AI 요청은 RabbitMQ 작업 큐에 넘겼습니다.
- **조회 성능** — 추천 피드를 Redis에 캐싱해 반복 조회 부담을 줄였습니다.

<img src="./assets/fillit-metrics-light.svg#gh-light-mode-only" width="100%" alt="프로젝트 성능 개선 전후: 처리량 4.3 → 10.1 RPS, 오류율 30% → 0%.">
<img src="./assets/fillit-metrics-dark.svg#gh-dark-mode-only" width="100%" alt="프로젝트 성능 개선 전후: 처리량 4.3 → 10.1 RPS, 오류율 30% → 0%.">

> **추천 피드 캐싱 전후** · 처리량 약 2.35배, 오류율 30% → 0%

**[Explore FILLIT →](https://github.com/hyeon-ztl/fil-lit#readme)**

---

### ShareDress

<img src="./assets/sharedress-logo.svg" height="48" alt="ShareDress 서비스 로고">

**사용자 참여형 패션 추천 플랫폼**  
우수 프로젝트 선정 · 7주 · 팀장 및 웹 개발

먼저 체험하고 가입할 수 있도록 바꾸고, 사용자가 막히는 지점을 데이터와 인터뷰로 찾았습니다.

- **인증과 이용 흐름** — guestToken 기반 비회원 체험과 인증 상태에 따른 화면 흐름을 설계했습니다.
- **이탈 개선** — GA4와 인터뷰로 사용자가 코디 추천 방법을 몰라 이탈한다는 점을 확인하고, 추천 흐름을 개선했습니다.

<img src="./assets/sharedress-metrics-light.svg#gh-light-mode-only" width="100%" alt="회원가입 전환율 4% → 21.3%. 프로젝트 측정 응답 시간 3,391ms → 902ms, 약 73.4% 감소.">
<img src="./assets/sharedress-metrics-dark.svg#gh-dark-mode-only" width="100%" alt="회원가입 전환율 4% → 21.3%. 프로젝트 측정 응답 시간 3,391ms → 902ms, 약 73.4% 감소.">

> **가입 전환율 4% → 21.3%** · 비회원 체험과 추천 흐름을 단계적으로 개선한 결과입니다. 추천 기능 진입 후 완료 전 이탈률은 약 70%에서 30%로 줄었습니다.

**[Explore ShareDress →](https://github.com/hyeon-ztl/ShareDress#readme)**
