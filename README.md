# 신인규

강남대학교 ICT융합공학부 소프트웨어전공 재학 중. 백엔드를 중심으로 모바일 앱, 배포와 운영까지 서비스를 끝까지 검증하고 맡아 개발합니다.
직접 만든 학교 공지 앱 **강림이**(App Store·Google Play 출시, 누적 약 800회 다운로드)를 운영하며 성능과 서버 안정성을 개선해 왔고, 실제 회사 의뢰 프로젝트 **메디우스 서비스 포털**(Java·Spring Boot)과 평가 하네스 기반의 **PINGPONG AI**를 개발했습니다.

`inkyu102077@gmail.com`

| `832ms → 5~11ms` | `약 800회` | `2.2MB → 6.7KB` | `19개+ · 672+ 커밋` |
| :---: | :---: | :---: | :---: |
| 강림이 공지 상세 API 평균 처리 시간 | 강림이 누적 다운로드 (iOS·Android) | 가장 무거운 게시판 목록 1페이지 | GitHub 저장소 · 2025.10 이후 본인 커밋 |

---

## 대표 프로젝트

> 운영 서비스 보안 및 회사 의뢰 프로젝트 특성상 대표 프로젝트 저장소는 비공개이며, 면접 시 코드와 `walkThrough` 문서 시연이 가능합니다.

### 01. 강림이 (강남대학교 공지 앱)
`2025.10 프로토타입 → 2026.01 서버 배포` · 2인 팀 · 백엔드 전체와 배포·운영 담당 · **출시·운영 중**

강남대학교 26개 게시판의 공지를 한 앱에 모으고, 구독한 키워드의 공지가 올라오면 푸시로 알려 줍니다. 기획부터 함께했고 서버, 크롤링, 알림, 배포와 운영을 맡았습니다.

<a href="https://apps.apple.com/us/app/%EA%B0%95%EB%A6%BC%EC%9D%B4-%EA%B0%95%EB%82%A8%EB%8C%80%ED%95%99%EA%B5%90-%EA%B3%B5%EC%A7%80%EC%95%B1/id6758569535"><img src="https://img.shields.io/badge/App%20Store-006DB8?style=flat-square&logo=appstore&logoColor=white" alt="App Store"></a> <a href="https://play.google.com/store/apps/details?id=com.campusnotice.fe"><img src="https://img.shields.io/badge/Google%20Play-006DB8?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play"></a>

`FastAPI` `SQLAlchemy 2 (async)` `APScheduler` `SQLite (운영)` `Expo Push / FCM` `Expo` `Docker` `GitHub Actions` `Oracle Cloud`

<table>
<tr>
<td width="250" valign="top">

<img src="assets/kangrimi-home.png" width="230" alt="강림이 메인 화면">

</td>
<td valign="top">

**개선 결과**

| 항목 | 전 | 후 |
| :--- | ---: | ---: |
| 공지 상세 API 처리 시간 (평균) | 832ms | 5 ~ 11ms |
| 1초를 넘는 상세 응답 | 4 / 20건 | 0 / 600회 |
| 가장 무거운 게시판의 목록 1페이지 | 2.2MB | 6.7KB |
| 26개 게시판 1페이지 응답 합계 | 3.5MB | 188KB |
| 푸시 발송 대상 게시판 | 5 / 26개 | 26 / 26개 |
| 달구지 시간표 동기화 | 연 365회 | 연 33회 |
| 백엔드 자동 테스트 | 50개 | 141개 (최신 148개) |

상세 응답 시간은 네트워크를 제외한 서버 내부 처리 시간이며 로컬 환경에서 측정했습니다.
목록은 응답 크기 기준이며, 같은 DB 스냅샷에 수정 전후 코드를 각각 실행해 비교했습니다.

</td>
</tr>
</table>

**문제를 푼 과정**

| 문제 | 원인 | 조치 |
| :--- | :--- | :--- |
| 공지 상세 응답에 약 1초 소요 | 캐시가 없으면 학교 사이트부터 크롤링한 뒤 응답 | DB 내용을 즉시 응답하고, 갱신은 백그라운드에서 URL당 10분에 한 번 |
| 목록 응답이 최대 2.2MB | 본문(평균 약 340자)이 아니라 과거 공지 일부에 저장된 base64 이미지(행당 최대 약 130만 자) | 목록은 앱이 쓰는 필드만 응답하고 본문·이미지·첨부는 지연 로딩. 앱 코드 변경 없음 |
| 구독해도 알림이 오지 않음 | 앱은 26개 게시판 구독을 받는데 서버는 5개만 발송. 구독 183건 중 66건(36%)이 해당 | DB 발송 이력으로 원인을 찾아 발송 대상을 26개 전체로 확대 |
| 안드로이드에서 공지 이미지가 안 열림 | 학교 서버가 중간 인증서를 보내지 않음 | 서버 측 이미지 프록시. 도메인 화이트리스트와 리다이렉트 단계별 검사로 SSRF 차단, 프록시 URL에 HMAC 서명 및 운영 서명 강제 전환 |
| 신규 공지 배치 전체가 롤백됨 | 정기·초기·수동 크롤링이 겹쳐 유니크 제약 위반 | 크롤링 진입점을 하나로 모으고 `asyncio.Lock`으로 직렬화. 실패 알림은 24시간 내 재전송 |
| 운영 서버 설정·외래 키 위험 | 운영 DB(SQLite) 외래 키 미활성화, 8000 포트 외부 노출, 게이트웨이 단일 IP로 rate limit 공유, 헬스체크 오탐 등 확인 | `PRAGMA foreign_keys=ON` 및 알림 이력 필터 적용, 포트 로컬 제한·`FORWARDED_ALLOW_IPS`·로그 볼륨·헬스체크·미사용 키 일괄 조치 |
| 외부 AI 리뷰의 Critical 6건 | 실제 코드, DB, API 응답과 대조하니 Critical로 남은 것은 1건. 나머지는 재현 불가 또는 원인이 다름 | 검증된 수정만 적용해 잘못된 진단 기반의 수정을 피함 |

---

### 02. 메디우스 서비스 포털 (의료기기 AS 기록 웹 서비스)
`2026.10–11` · 개인 · **실제 회사 의뢰** · 요구사항 정리부터 배포 파이프라인까지 · **회사 확인 후 오픈 예정**

미용·의료 레이저 수입사 (주)메디우스아이앤티의 AS 기록 서비스입니다. 현장 엔지니어는 휴대폰으로 그 자리에서 기록하고, 사무실에서는 PC로 조회·검색·리포트·통계를 봅니다. 장비 시리얼 하나로 전체 AS 이력을 추적할 수 있게 설계했습니다.

<div align="center">
  <img src="assets/medius-home.png" width="680" alt="메디우스 서비스 포털 화면"><br/>
  <sub>개발용 가상 샘플 데이터 화면</sub>
</div>

<br/>

- 접수번호(`MI-연도-순번`)는 UPSERT 한 문장으로 동시에 접수해도 중복 없이 발급하고, 같은 접수의 동시 수정은 `@Version` 낙관적 락으로 처리
- QueryDSL 동적 검색, 장비·핸드피스 시리얼별 AS 이력으로 의료기기 추적성 확보
- 모든 변경의 감사 로그(누가·언제·왜·전/후)와 내용 수정 시 변경 사유 입력 필수화
- 세션 로그인과 역할별 권한(관리자·작성자·조회), CSRF 보호
- 현장용 PWA: 카메라 사진 첨부, 손가락 서명, 서비스 리포트 인쇄·PDF
- Flyway 마이그레이션 8단계, PostgreSQL Testcontainers 기반 테스트 129개(N+1 쿼리 카운트 검증 포함), Docker·Caddy(HTTPS)·GitHub Actions 배포
- 단계별 코드 설명 문서 11편과 트러블슈팅 기록 9건을 직접 정리

`Java 21` `Spring Boot 4` `JPA` `QueryDSL` `Spring Security` `Flyway` `PostgreSQL` `React` `TypeScript` `Tailwind` `Docker` `AWS Lightsail`

---

### 03. RouteMon (대체운동 추천 + 성장형 캐릭터 피트니스 앱)
`2026.10–12` · 2인 팀(강의 프로젝트) · 개발 전체와 일정 담당 · **커밋 285개**

헬스장 기구가 비었거나 통증이 있을 때 같은 부위의 대체운동을 바로 바꿔 주고, 운동한 부위대로 캐릭터 '머슬몬'이 자라는 앱입니다. 앱과 서버를 모두 구현했습니다.

`API 23개` · `앱 화면 14개` · `자동 테스트 231개 (서버 93 · 앱 138)`

<table>
<tr>
<td align="center" width="33%"><img src="assets/routemon-home.png" width="210" alt="RouteMon 홈 화면"><br/><sub>머슬몬 성장 홈</sub></td>
<td align="center" width="33%"><img src="assets/routemon-workout.png" width="210" alt="RouteMon 운동 기록 화면"><br/><sub>운동 세트 기록</sub></td>
<td align="center" width="33%"><img src="assets/routemon-alternatives.png" width="210" alt="RouteMon 대체운동 추천 화면"><br/><sub>실시간 대체운동 추천</sub></td>
</tr>
</table>

- 대체운동 점수와 EXP 정산 공식을 기획서대로 구현하고 공식마다 단위 테스트 배치
- 같은 세션 ID를 다시 보내도 중복 정산하지 않는 멱등 운동 완료 API
- 게스트 토큰으로 가입 없이 시작하고, 가입하면 JWT로 전환 (`ADR 0001`)
- PR마다 GitHub Actions에서 서버 테스트·앱 타입체크·린트·테스트, 데모 흐름은 Maestro로 에뮬레이터에서 처음부터 끝까지 자동 검증
- 구현·코드 리뷰·디자인 리뷰·페르소나 평가를 나눈 에이전트 체계로 개발

`Spring Boot 4` `Java 21` `Spring Security` `JPA` `PostgreSQL 16` `Expo SDK 58` `TypeScript` `TanStack Query` `Zustand` `Maestro`

---

### 04. PINGPONG AI (탁구 경기 영상 분석)
`2026.11~` · 개인 프로젝트 · 기획, 컴퓨터 비전 파이프라인, 웹, 평가 하네스 전부 · **진행 중**

고정해서 찍은 탁구 경기 영상을 올리면 득점, 스코어, 착지점, 서브·3구 공격, 랠리 길이별 승률, 하이라이트를 분석합니다. 딥러닝 모델 없이 기하와 영상 처리로 공을 따라가고, 탁구 규칙으로 득점을 판정합니다.

`Python` `FastAPI` `OpenCV` `MediaPipe` `React 19` `Vite` `Tailwind` `pytest` `GitHub Actions`

| 1. 좌표계 | 2. 카메라 추정 | 3. 공 검출 | 4. 궤적 연결 | 5. 이벤트 | 6. 경기 판정 | 7. 자세 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 탁구대 네 모서리로 호모그래피, 실제 비율로 네트 방향 판정 | 초점거리·위치를 역산해 공이 보여야 할 크기 계산 | 배경·프레임 차분 + 크기·색·고립도 필터 | 운동 연속성으로 연결, 4프레임 이하 공백만 보간 | 속도 꺾임으로 바운스, 진행 방향 반전으로 타구 | 탁구 규칙으로 득점·스코어·게임·서브 순서 판정 | MediaPipe Pose, 엔드라인 주변 확대 검출 |

- **정확도와 한계**: `0.389 → 0.806` (공 오검출 수정 후 득점 판정, 합성 3개 시드 평균) / `0.60 / 0.96` (실제 영상 기준선 공 재현율 / 정밀도)
- **측정 기준**: 인식하지 못한 값은 가짜 숫자로 채우지 않고 `-`나 "추정", 인식 품질 경고로 표시합니다. 합성 영상에 정답 공 위치를 넣으면 득점 판정이 11/12까지 올라가는 것을 보고, 병목이 판정 로직이 아니라 공 추적이라는 점을 확인했습니다.
- **평가 하네스**:
  - 실제 영상 채점기로 공·사람·바운스 위치를 지표별로 측정하고, 개선은 이 점수로만 판단
  - 채점기와 확정 정답 라벨은 수정 금지 (`PreToolUse` 훅으로 에이전트 수정 및 CI 미통과 머지 차단, 훅 테스트 18개)
  - 모든 작업을 GitHub 이슈로 시작하고 `walkThrough` 기록 19건으로 진단·측정·남은 문제를 정리
  - 실패한 회차도 기록표에서 지우지 않으며, 다음 단계는 TrackNet 계열 공 검출기 학습

---

## AI 에이전트와 일하는 방식

Claude Code와 Antigravity로 개발 속도를 높이되, 결과를 믿기 전에 검증하는 장치를 먼저 만들고 프로젝트마다 규칙(`AGENTS.md`)과 훅으로 고정합니다.

| 원칙 | 적용 방식 |
| :--- | :--- |
| **01. 이슈에서 시작해 기록으로 끝낸다** | 작업은 GitHub 이슈로 열고, 끝나면 `walkThrough`에 증상·진단·변경·측정 결과·남은 문제를 남김 |
| **02. 기준은 AI가 고칠 수 없게** | 공식 테스트, 채점기, 정답 라벨은 `PreToolUse` 훅으로 수정을 막아 테스트를 맞추려고 기준을 바꾸는 일을 차단 |
| **03. 완료 보고는 다시 확인한다** | 서브에이전트가 완료라고 해도 검사를 직접 다시 실행. 외부 AI 리뷰도 실제 코드·DB와 대조한 뒤 반영 |
| **04. 역할을 나누고 비용을 잰다** | 구현, 코드 리뷰, 디자인 리뷰를 다른 에이전트에 맡기고, 긴 로그 확인 같은 단순 작업은 보조 에이전트에 위임 |
| **05. 설명할 수 있어야 끝이다** | AI와 함께 쓴 코드는 읽는 순서, 설계 이유, 버린 대안을 문서로 정리해 직접 읽고 고쳐 봄 |
| **06. 실패도 지우지 않는다** | 실패한 시도와 원인을 기록표에 그대로 남기고, 정확도처럼 불리한 숫자도 있는 그대로 기록 |

---

## 그 밖의 작업

<table>
<tr>
<td width="50%" valign="top">
  <img src="assets/alumni80-og.jpg" width="100%" alt="강남을 빛낸 동문 80인 온라인 전시"><br/><br/>
  <strong>강남대 총동문회 「강남을 빛낸 동문 80인」 온라인 전시</strong><br/>
  <sub>2026.11–12 · 운영 중 · <a href="https://knu-alumni80.vercel.app">knu-alumni80.vercel.app</a></sub><br/><br/>
  개교 80주년 전시 사이트와 총동문회 포털 시연 페이지. 구글 시트를 원본으로 두고 GitHub Actions가 매시간 읽어 80명·열 이름·중복·사진 파일을 검증한 뒤, 바뀐 경우에만 커밋해 자동 배포. 두 페이지 데이터 불일치를 커밋 전에 잡는 점검 스크립트 구현.<br/><br/>
  <code>HTML/CSS/JS</code> <code>Python</code> <code>GitHub Actions</code> <code>Vercel</code>
</td>
<td width="50%" valign="top">
  <img src="assets/aura-x1-poster.png" width="100%" alt="AURA-X1 무안경 3D 홀로그램 광고"><br/><br/>
  <strong>AURA-X1 무안경 3D 홀로그램 광고</strong><br/>
  <sub>2026.11–12 · 디지털 미디어 기말</sub><br/><br/>
  웹캠으로 관람자 얼굴 3D 위치를 추적해 비대칭 원근 투영(off-axis frustum)을 매 프레임 계산, 손 제스처로 헤드폰 9개 부품을 분해하고 악기를 연주하며 Python(MediaPipe)과 Processing을 UDP로 연결(웹캠 미연결 시 마우스 모드 자동 전환, 약 6,400줄).<br/><br/>
  <code>Processing 4 (P3D)</code> <code>Python</code> <code>OpenCV</code> <code>MediaPipe</code> <code>Gemini API</code>
</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">
  <img src="assets/codebite-map.png" width="220" alt="코드 한입 스테이지 맵"><br/><br/>
  <div align="left">
  <strong>코드 한입 (CodeBite)</strong><br/>
  <sub>2026.03–07 · 팀 프로젝트 · <a href="https://github.com/CodeBiteApp/frontend">Frontend 저장소</a></sub><br/><br/>
  4지선다·OX·단답·매칭 퀴즈로 CS 개념을 익히는 학습 앱. Kakao·GitHub·Google OAuth2 소셜 로그인, 팔로우·유저 검색·랭킹 API를 만들고 검색 결과의 팔로우 여부 조회에서 N+1 쿼리 제거. 상점·아이템·배너, 북마크, 푸시 알림을 서버부터 앱 화면까지 개발.<br/><br/>
  <code>Spring Boot 3</code> <code>Java 21</code> <code>Spring Security</code> <code>JWT</code> <code>JPA</code> <code>PostgreSQL</code> <code>Expo</code>
  </div>
</td>
<td width="50%" valign="top" align="center">
  <img src="assets/lecture-insight.png" width="220" alt="LectureInsight 시험 대비 사이트"><br/><br/>
  <div align="left">
  <strong>LectureInsight · 시험 대비 사이트</strong><br/>
  <sub>2026.12 · 개인</sub><br/><br/>
  강의 교안 PDF와 녹취(STT)를 규칙 기반으로 교차 분석해 S~C 등급으로 분류하고 Streamlit 대시보드를 연결. 과목별 정리 페이지는 Vercel에 배포하며 원본 강의 자료 혼입 여부를 빌드 스크립트가 자체 점검.<br/><br/>
  <code>Python</code> <code>Streamlit</code> <code>Vercel</code>
  </div>
</td>
</tr>
</table>

- **Agent Graph · agent-rules** (`2026.11 · 개발 도구`): `Agent Graph`는 병렬 에이전트의 Run → 작업 → 워커 연결을 Orca 사이드바에 외부 라이브러리 없이 HTML/CSS와 SVG로 시각화(변환 로직 단위 테스트 포함). `agent-rules`는 여러 PC의 Claude Code·Antigravity 전역 규칙을 한 저장소로 관리하는 멱등 설치 스크립트. (`TypeScript` `SVG` `PowerShell` `Bash`)
- **학습 웹앱 3종과 첫 프로젝트들** (`2025.10–2026.10`): `EXAM MASTER DOSSIER`(빌드 없는 정적 웹, 마크다운·KaTeX 렌더링·자동 채점), `Network Bite`·`TestPractice`(React·TypeScript 과목별 퀴즈·모의고사), `순환`·`Cafe_Reservation`(Spring Boot 4·JPA·SSR), `다이어리 리뷰`(Express·MongoDB·JWT 백엔드), `강남대 공지 크롤러`(강림이의 시작).

---

## 기술 스택 및 자격

| 영역 | 기술 |
| :--- | :--- |
| **Backend** | `Python` `FastAPI` `SQLAlchemy (async)` `Java 21` `Spring Boot` `Spring Security` `JPA` `QueryDSL` `Flyway` |
| **Database** | `PostgreSQL` `SQLite` `MongoDB` |
| **App · Web** | `React Native` `Expo` `TypeScript` `React` `Vite` `Tailwind CSS` |
| **Infra** | `Docker` `GitHub Actions` `Oracle Cloud` `AWS (EC2·Lightsail)` `Vercel` `Caddy` |
| **Test** | `pytest` `JUnit` `Testcontainers` `Jest` `Maestro (E2E)` |
| **Vision · AI** | `OpenCV` `MediaPipe` `Gemini API` `Claude Code` `Antigravity` `Orca` |
| **자격증** | `SQL 개발자(SQLD)` (한국데이터산업진흥원, 2025.04) |

---

## 걸어온 길

| 시기 | 주요 작업 |
| :--- | :--- |
| `2025.10` | 첫 팀 프로젝트(다이어리 리뷰), 공지 크롤러 프로토타입 |
| `2026.01` | 강림이 백엔드 재설계와 첫 서버 배포 |
| `2026.03` | 코드 한입: Spring Boot 백엔드와 앱 연동 |
| `2026.10` | RouteMon, 메디우스 서비스 포털 |
| `2026.11` | PINGPONG AI, AURA-X1, 총동문회 80인 전시 |
| `지금` | 강림이 유지보수, PINGPONG AI 공 검출 개선 |