<img src="assets/banner.png" alt="Kim Gunwoo" width="100%">

### 안녕하세요, 김건우입니다.

게임과 웹 서비스를 만듭니다. 알까기 게임은 2027년 스팀 출시를 준비하고 있고, 사주 사이트 [gallida.com](https://gallida.com)을 운영하고 있습니다.
만든 기능은 테스트와 숫자로 확인하고, 문제가 나오면 원인을 찾아 다시 생기지 않게 고칩니다.
컴퓨터공학을 전공했고, 게임 개발과 기획, PM 일을 하고 싶습니다.

<table>
  <tr>
    <td align="center" width="300"><h3>37종 · 7개 언어</h3>알까기 대난투의<br>증강 수와 지원 언어</td>
    <td align="center" width="300"><h3>27,664판</h3>market-lens의 예측 구간을<br>과거 데이터로 채점한 횟수</td>
    <td align="center" width="300"><h3>24개 중 23개</h3>사주의 절기 계산이 공개 만세력과<br>1분 안으로 맞은 개수</td>
  </tr>
</table>

## 강점

- **기획부터 출시 준비까지 한 번 끝까지 가 봤습니다.** 알까기 대난투에서 규칙과 증강을 정하고, 구현하고, 7개 언어로 옮기고, 스팀 상점 페이지까지 준비했습니다.
- **밸런스와 품질을 도구로 확인합니다.** 알까기 대난투는 자동 대전 도구로, Voyager Atelier는 밸런스 시뮬레이터로 수치를 돌려 본 뒤에 고쳤습니다.
- **문제가 나오면 원인을 찾아 구조를 바꿉니다.** market-lens는 방향 예측 적중률이 55.0%에 그치자, 82.2%가 맞는 변동 폭 예측을 중심으로 화면을 다시 짰습니다. Voyager Atelier는 세이브가 다른 계정과 섞이는 문제를 세이브에 주인을 기록하는 방식으로 막았습니다.

## 기술

**주력**&nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**경험**&nbsp;
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser_3-8A2BE2?style=flat-square)
![Godot](https://img.shields.io/badge/Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

| 기술 | 사용한 프로젝트 |
|---|---|
| TypeScript, React | 사주, Voyager Atelier, market-lens 화면 |
| Python, FastAPI, pandas, LightGBM | market-lens |
| Cloudflare Workers, GitHub Actions | 사주 배포, market-lens 매일 재학습 |
| Godot 4, Phaser 3 | 알까기 대난투, Voyager Atelier, market-lens 공장 화면 |
| Java, Spring Boot | 책임 (KT 에이블스쿨 4차 미니프로젝트) |

## 프로젝트

### 1. 알까기 대난투 (Alkkagi Brawl) — 2인 대전 게임

`2026.10 ~ 현재` `Godot 4 · GDScript · GD-Sync` `2027년 스팀 출시 예정`

<img src="assets/alkkagi-play.gif" alt="알까기 대난투 플레이 영상" width="100%">

스팀 상점에 올릴 소개 영상의 일부입니다. [전체 영상 보기(50초)](assets/alkkagi-trailer.mp4)

돌을 튕겨 상대 돌을 판 밖으로 밀어내는 알까기에, 판마다 골라 쓰는 증강을 더한 게임입니다. 한 PC에서 번갈아 하거나 방 코드로 온라인 대전을 할 수 있습니다.

- **맡은 일** — 기획, 물리와 규칙, 증강 37종과 시너지 35종, 마무리 기술(빙하기·블랙홀·군부 쿠데타) 연출, 온라인 대전, 7개 언어 번역 적용, 스팀 상점 페이지 준비까지 개발 전반을 맡았습니다. 개발 저장소의 커밋 800개 중 736개를 작성했습니다.
- **선택 이유** — Voyager Atelier를 만들면서 느낀 점, 보완할 점, 해 보고 싶던 것을 정리해 다음 게임에 직접 적용해 보고 싶었습니다. 엔진은 새로 나온 Godot 4.7을 골랐고, 그에 맞게 가볍게 만들 수 있는 게임으로 알까기를 정했습니다.
- **문제** — 증강이 늘어날수록 두 증강이 겹칠 때만 나타나는 오류가 많아졌고, 사람이 직접 해 보는 것으로는 다 찾을 수 없었습니다.
- **해결** — 증강과 시너지를 무작위로 섞어 대전을 반복하는 자동 대전 도구를 만들고, 증강을 하나씩 다시 확인하는 점검을 22차례 진행했습니다. 예를 들어 눈보라가 끝난 뒤 얼음판의 마찰이 원래 값으로 돌아가지 않던 문제를 여기서 찾았고, 고치기 전에 실패하는 테스트를 먼저 만들어 두었습니다.
- **검증** — 내보낸 실행 파일 두 개를 띄워 온라인 대전을 자동으로 진행시키는 방식으로 출시 빌드를 확인합니다.

**직무와 이어지는 부분**
- 게임 기획: 증강 37종과 시너지 35종의 규칙, 조합, 수치를 정하고 플레이해 보며 조정
- 게임 개발: 물리 기반 대전, 호스트가 결과를 정하는 온라인 동기화
- PM: 번역, 상점 페이지, 출시 빌드 점검처럼 출시에 필요한 일을 로드맵과 할 일 문서로 관리

`키워드` Godot · GDScript · 시스템 기획 · 밸런스 · 네트워크 동기화 · 현지화 · Steam

스팀웍스에 가입해 2027년 출시를 목표로 상점 페이지와 빌드를 준비하고 있습니다. 출시 전이라 저장소(`amugeona0159/AugmentAlkkagi-solo`)는 비공개로 두었습니다.

### 2. Voyager Atelier — 브라우저 몬스터 수집 RPG

`2인 팀 · 기여도 약 60%` `2026.03 ~ 2026.09` `React 19 · TypeScript · Phaser 3 · Zustand · Prisma` `졸업작품`

<img src="assets/voyager.jpg" alt="Voyager Atelier 베이스캠프와 탑 전투" width="100%">

마을에서 준비하고, 탑에서 전투하고, 숲에서 몬스터와 재료를 모으는 브라우저 RPG입니다. 졸업작품 전시회에 출품했습니다.

- **배경** — 졸업작품으로 만들었습니다. 포켓몬을 좋아해서, 몬스터를 모으고 키우는 RPG를 직접 만들어 보기로 했습니다.
- **맡은 일** — 커밋 기록 기준으로 정리하면 다음과 같습니다.
  - 전투: 턴제 전투 화면과 커맨드 메뉴, 상태이상 지속 턴, 적이 기대 데미지로 기술을 고르는 AI, 50층 보스
  - 탑·숲·공방: 층별 적 구성, 숲 탐험의 재도전 비용과 둥지 선택, 장비 제작과 강화
  - 서버: 계정 인증, 기기 간 세이브 동기화, 접속 기록을 쌓는 관리자 페이지
  - 화면: 베이스캠프 이동과 충돌 처리, 퀘스트 로그, 공용 UI 컴포넌트
  - 테스트: 단위 테스트 파일 42개, E2E 시나리오 16개, 밸런스 시뮬레이터
- **막힌 지점** — 한 브라우저를 두 사람이 쓰면 새 계정이 앞 사람의 파티와 재료를 그대로 물려받았습니다. 로그아웃할 때 토큰만 지우고 세이브는 브라우저에 남겨 두었기 때문인데, 새 계정은 서버 세이브가 비어 있어서 그 상태가 첫 세이브로 올라가 버렸습니다.
- **해결** — 세이브에 주인 계정을 기록하고, 로그인한 계정과 주인이 다르면 그 시점에 지우도록 바꿨습니다. 로그아웃할 때 지우지 않은 이유는, 같은 사람이 다시 들어왔을 때 서버 없이 진행한 내용까지 사라지기 때문입니다.

**직무와 이어지는 부분**
- 게임 기획: 데미지·명중·타입 상성 공식, 몬스터 25종과 50층 탑의 층별 보스 수치 설계
- 게임 개발: 전투 로직과 화면을 나눈 구조, 서버 세이브 동기화
- PM: 요구사항 명세서 111개 항목(기능 81, 비기능 25, 향후 계획 5)을 우선순위·상태·담당자와 함께 관리. 이 중 79개를 담당했고 104개를 완료

`키워드` 전투 시스템 · 밸런스 시뮬레이션 · React · Phaser 3 · 세이브 동기화 · E2E 테스트

[저장소 보기](https://github.com/peeta0126/monster-rpg)

### 3. market-lens — 차트 분석·예측 도구

`개인 프로젝트` `2026.08 ~ 현재` `Python · FastAPI · pandas · LightGBM · React · Phaser 3`

<img src="assets/market-lens.jpg" alt="market-lens 예측 화면" width="100%">

암호화폐·미국주식·국내주식 차트에서 지금과 비슷했던 과거 구간을 찾고, 그 뒤 가격이 실제로 움직인 경로를 현재 차트에 겹쳐 보여 줍니다.

- **문제** — 예측 도구는 대부분 방향만 말하고, 그 예측이 과거에 얼마나 맞았는지는 보여 주지 않습니다.
- **판단** — 27,664판을 채점해 보니 방향 적중률은 55.0%였고, 80% 구간 예측은 82.2%가 맞았습니다. 그래서 화면의 중심을 "오를까 내릴까"에서 "얼마나 움직일까"로 옮겼습니다.
- **결과** — 지표 35종, 유사 구간 검색(DTW), 이벤트 스터디, 분위수 예측 모델을 구현했습니다. 모델이 변동성 기준선을 넘지 못하면 그 모델을 쓰지 않고, 쓰지 않았다는 사실을 화면에 표시합니다.
- **운영** — GitHub Actions로 매일 다시 학습시키고, 새 모델이 기존 모델을 일정 폭 이상 이길 때만 교체합니다.

**화면이 둘입니다.** 위의 차트 화면은 분석과 예측을 보는 곳이고, 아래의 "내 주식 공장"은 같은 서버 위에서 내 계좌를 보는 화면입니다.

<img src="assets/market-lens-factory.png" alt="market-lens 내 주식 공장 화면" width="100%">

- **무엇을 보여 주나** — 가진 종목 하나가 생산 라인 하나입니다. 쌓인 상자의 높이는 산 값 대비 지금 가치이고, 칠판에는 수익률, 창밖 날씨에는 시장 지수가 나옵니다. 그림에 붙인 뜻은 표 한 벌로 관리해서, 뜻 없이 움직이는 요소가 생기지 않게 했습니다.
- **주문** — 토스증권 Open API로 실제 주문까지 이어집니다. 서버가 먼저 확인표를 만들고, 화면은 그 확인표 번호만 다시 보내는 두 단계를 거쳐야 주문이 나갑니다. 화면에 보인 내용과 실제로 나가는 주문이 달라지지 않게 하려는 구조입니다.
- **검증** — 토스 명세의 응답 예시로 가상 토스 서버를 만들어, 실제 돈을 쓰지 않고 주문 흐름을 끝까지 확인합니다. 화면 검사는 응답을 끼워 넣는 방식으로 52개 항목을 자동으로 돌립니다.

저장소 이름은 `stock-btc`이고, 프로그램 이름이 market-lens입니다. [저장소 보기](https://github.com/amugeona0159/stock-btc)

**직무와 이어지는 부분**
- 게임 개발: 계좌를 방치형 게임처럼 보여 주는 공장 화면을 Phaser 3로 구현
- 게임 기획: 그림의 움직임 하나하나에 실제 데이터의 뜻을 붙이고, 뜻 없는 연출은 넣지 않는 규칙을 문서로 관리
- PM: 실제 주문이 나가는 기능이라 확인 단계와 가상 서버 검증을 먼저 만들고 기능을 붙임

`키워드` Python · FastAPI · 시계열 · 검증 · Phaser 3 · 외부 API 연동

### 4. 사주 — 명식 계산·풀이 서비스

`개인 프로젝트` `2026.03 ~ 현재` `TypeScript · React · Vite · Cloudflare Workers`

<img src="assets/saju-main.jpg" alt="사주 서비스 대표 화면" width="100%">

<img src="assets/saju.jpg" alt="사주 결과 화면" width="100%">

위는 서비스 대표 화면, 아래는 예시 생년월일로 뽑은 결과 화면입니다. 풀이 본문은 흐리게 처리했습니다.

생년월일과 태어난 시각·장소를 입력하면 명식을 계산하고 글로 풀어 주는 서비스입니다. [gallida.com](https://gallida.com)에서 운영하고 있습니다.

- **문제** — 사주 사이트마다 결과가 다른데, 사용자는 어느 쪽이 맞는지 확인할 방법이 없습니다.
- **판단** — 절기 표를 입력해 두는 대신 태양의 위치를 천문 계산으로 구했습니다. 표는 출처마다 값이 다르고, 틀려도 검증하기 어렵기 때문입니다.
- **결과** — 2025년 24절기 중 23개가 공개 만세력과 1분 안으로 맞았습니다. 1954~61년의 표준시, 서머타임, 출생지 경도에 따른 시각 차이도 계산에 넣었습니다.
- **한계 표시** — 유파에 따라 답이 갈리는 8개 항목은 양쪽 방식으로 모두 계산하고, 결과가 실제로 달라지는 경우에만 안내합니다.

유료 풀이 코드가 들어 있어 저장소는 비공개로 두었습니다.

**직무와 이어지는 부분**
- 개발: 계산 결과를 외부 기준과 맞춰 보는 테스트, 서버리스 배포
- 기획: 무료 풀이와 유료 풀이의 범위를 나누고, 결과가 갈리는 지점을 사용자에게 설명하는 방식 설계
- PM: 실제 도메인에서 서비스를 운영하며 고쳐 나감

`키워드` TypeScript · React · 도메인 로직 · 테스트 · Cloudflare Workers · 서비스 운영

## AI 활용과 문서화

개발에 Claude와 GPT를 씁니다(Claude Code, Codex). 코드를 맡기는 것보다, 일을 문서로 남기고 그 문서를 기준으로 확인하는 데 더 공을 들입니다.

- **작업을 문서로 이어 갑니다.** 게임 설계, 증강 목록과 수치 공식, 네트워크 구조, 테스트 보고서, 로드맵, 인계 문서를 AI와 함께 쓰고 고칩니다. 알까기 대난투 저장소에 문서 106개, market-lens에 22개가 있습니다.
- **두 도구가 같은 기준으로 일하게 합니다.** 저장소마다 규칙 문서(`CLAUDE.md`, `AGENTS.md`)를 두고, 한쪽에서 정한 방식은 문서로 남겨 다른 쪽도 그대로 따르게 합니다. 같은 실수가 나오면 그 이유를 규칙 문서에 추가합니다.
- **테스트를 통과해야 반영합니다.** market-lens는 서버 테스트 699개와 화면 검사 52개 항목을 돌립니다. 오류를 고칠 때는 고치기 전에 실패하는 테스트를 먼저 만듭니다.
- **화면은 직접 띄워서 봅니다.** 그림이 들어가는 화면은 실행해서 캡처한 결과로 확인합니다.
- **근거가 확인된 것만 제품에 넣습니다.** market-lens에서 방향 예측을 가려내는 규칙을 세 가지 방식으로 만들어 검정했고, 통계적으로 확인된 변동 폭 예측만 남겼습니다.

## 교육 과정에서 한 프로젝트

| 프로젝트 | 내용 | 맡은 일 |
|---|---|---|
| [책임](https://github.com/KT-AIVLE-miniProject-4th/walking_library) · KT 에이블스쿨 4차 미니프로젝트 (6인) | 글을 책으로 등록하고 AI로 표지를 만드는 창작 플랫폼. React 화면과 [Spring Boot 서버](https://github.com/KT-AIVLE-miniProject-4th/walking_library_backend) | 도서 목록 정렬(등록순·인기순·가나다순), 로그인 상태에 따른 버튼 표시, 헤더·푸터. 서버에서는 좋아요 API의 예외 처리와 트랜잭션, 도서 입력값 검증, Postman 요청 모음. 팀 문서와 README 작성. 기여도 약 20% (이슈 40개 중 7개, 커밋 126개 중 32개) |
| AI 강사 Agent · KT 에이블스쿨 3차 미니프로젝트 | PDF 교안을 넣으면 강의 영상을 만들어 주는 에이전트 | 대본에서 설명 중인 부분을 확대해 보여 주는 영상 변환, 영상 생성 시간을 줄이는 캐싱 |
| CrewSpace · 학교 프로젝트 | React · TypeScript 웹앱 | 로그인과 회원 관리 기능 10개. 가입 신청을 관리자가 승인하는 3단계 흐름, 학번 일부 가림 처리 |

## 학력·교육

- 컴퓨터공학과 졸업
- KT 에이블스쿨 10기 AI 개발자 트랙 (2026)
- 엘리스 교육 프로그램 (2022)
