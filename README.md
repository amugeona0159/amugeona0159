<img src="assets/banner.png" alt="Kim Gunwoo" width="100%">

### 안녕하세요, 김건우입니다.

컴퓨터공학을 전공했고 웹 서비스와 게임을 만들어 왔습니다.
기능을 만든 뒤에는 결과가 맞는지 숫자로 확인하고, 틀리는 구간이 있으면 숨기지 않고 화면에 적어 둡니다.
지금은 KT 에이블스쿨 AI 개발자 트랙에서 데이터 분석과 AI 모델을 배우고 있습니다.

<table>
  <tr>
    <td align="center" width="33%"><h3>27,664판</h3>market-lens의 예측 구간을<br>과거 데이터로 채점한 횟수</td>
    <td align="center" width="33%"><h3>24개 중 23개</h3>사주의 절기 계산이 공개 만세력과<br>1분 안으로 맞은 개수</td>
    <td align="center" width="33%"><h3>37종 · 7개 언어</h3>알까기 대난투의<br>증강 수와 지원 언어</td>
  </tr>
</table>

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

| 기술 | 사용한 프로젝트 |
|---|---|
| TypeScript, React | 사주, Voyager Atelier, market-lens 화면 |
| Python, FastAPI, pandas, LightGBM | market-lens |
| Cloudflare Workers, GitHub Actions | 사주 배포, market-lens 매일 재학습 |
| Phaser 3, Godot 4 | Voyager Atelier, 알까기 대난투 |

## 프로젝트

### 1. market-lens — 차트 분석·예측 도구

`개인 프로젝트` `2026.08 ~ 현재` `Python · FastAPI · pandas · LightGBM · React`

<img src="assets/market-lens.jpg" alt="market-lens 예측 화면" width="100%">

암호화폐·미국주식·국내주식 차트에서 지금과 비슷했던 과거 구간을 찾고, 그 뒤 가격이 실제로 움직인 경로를 현재 차트에 겹쳐 보여 줍니다.

- **문제** — 예측 도구는 대부분 방향만 말하고, 그 예측이 과거에 얼마나 맞았는지는 보여 주지 않습니다.
- **판단** — 27,664판을 채점해 보니 방향 적중률은 55.0%였고, 80% 구간 예측은 82.2%가 맞았습니다. 그래서 화면의 중심을 "오를까 내릴까"에서 "얼마나 움직일까"로 옮겼습니다.
- **결과** — 지표 35종, 유사 구간 검색(DTW), 이벤트 스터디, 분위수 예측 모델을 구현했습니다. 모델이 변동성 기준선을 넘지 못하면 그 모델을 쓰지 않고, 쓰지 않았다는 사실을 화면에 표시합니다.
- **운영** — GitHub Actions로 매일 다시 학습시키고, 새 모델이 기존 모델을 일정 폭 이상 이길 때만 교체합니다.

[저장소 보기](https://github.com/amugeona0159/stock-btc)

### 2. 사주 — 명식 계산·풀이 서비스

`개인 프로젝트` `2026.03 ~ 현재` `TypeScript · React · Vite · Cloudflare Workers`

<img src="assets/saju.jpg" alt="사주 서비스" width="100%">

생년월일과 태어난 시각·장소를 입력하면 명식을 계산하고 글로 풀어 주는 서비스입니다. [gallida.com](https://gallida.com)에서 운영하고 있습니다.

- **문제** — 사주 사이트마다 결과가 다른데, 사용자는 어느 쪽이 맞는지 확인할 방법이 없습니다.
- **판단** — 절기 표를 입력해 두는 대신 태양의 위치를 천문 계산으로 구했습니다. 표는 출처마다 값이 다르고, 틀려도 검증하기 어렵기 때문입니다.
- **결과** — 2025년 24절기 중 23개가 공개 만세력과 1분 안으로 맞았습니다. 1954~61년의 표준시, 서머타임, 출생지 경도에 따른 시각 차이도 계산에 넣었습니다.
- **한계 표시** — 유파에 따라 답이 갈리는 8개 항목은 양쪽 방식으로 모두 계산하고, 결과가 실제로 달라지는 경우에만 안내합니다.

유료 풀이 코드가 들어 있어 저장소는 비공개로 두었습니다.

### 3. 알까기 대난투 (Alkkagi Brawl) — 2인 대전 게임

`3인 팀` `2026.10 ~ 현재` `Godot 4 · GDScript · GD-Sync` `스팀 출시 준비 중`

<img src="assets/alkkagi.jpg" alt="알까기 대난투 증강 선택 화면" width="100%">

돌을 튕겨 상대 돌을 판 밖으로 밀어내는 알까기에, 판마다 골라 쓰는 증강을 더한 게임입니다. 한 PC에서 번갈아 하거나 방 코드로 온라인 대전을 할 수 있습니다.

- **맡은 일** — 증강을 22종에서 37종으로 늘리고, 증강 조합으로 켜지는 시너지 35종과 마무리 기술(빙하기·블랙홀·군부 쿠데타)을 만들었습니다. 7개 언어 번역 적용과 스팀 상점 페이지 준비도 맡았습니다.
- **검증** — 증강끼리 겹칠 때 생기는 오류를 찾으려고 자동 대전 도구를 만들었고, 내보낸 실행 파일로 온라인 대전까지 자동으로 돌려 확인합니다.
- **기여** — 현재 개발 저장소의 커밋 800개 중 736개를 작성했습니다.

출시 전이라 현재 저장소는 비공개입니다. 11월까지의 초기 버전은 [팀 저장소](https://github.com/peeta0126/AugmentAlkkagi)에서 볼 수 있습니다.

### 4. Voyager Atelier — 브라우저 몬스터 수집 RPG

`2인 팀` `2026.03 ~ 2026.09` `React 19 · TypeScript · Phaser 3 · Zustand · Prisma` `졸업작품`

<table>
  <tr>
    <td><img src="assets/voyager-camp.jpg" alt="베이스캠프"></td>
    <td><img src="assets/voyager-battle.jpg" alt="탑 전투"></td>
  </tr>
</table>

마을에서 준비하고, 탑에서 전투하고, 숲에서 몬스터와 재료를 모으는 브라우저 RPG입니다. 졸업작품 전시회에 출품했습니다.

- **맡은 일** — 턴제 전투(데미지·명중·타입 상성 계산, 레벨업과 기술 습득), 계정과 세이브 서버, 관리자 페이지, 밸런스 시뮬레이터를 만들었습니다.
- **결과** — 계정을 만들면 세이브가 서버에 저장되어 다른 기기에서 이어서 할 수 있습니다. 몬스터 12종과 보스 4종의 수치는 시뮬레이터로 돌려 본 결과를 바탕으로 맞췄습니다.
- **검증** — 전투, 세이브 동기화, 엔딩까지의 진행을 E2E 테스트로 확인합니다.

[저장소 보기](https://github.com/peeta0126/monster-rpg)

## 학력·교육

- 컴퓨터공학과 졸업
- KT 에이블스쿨 10기 AI 개발자 트랙 (2026)
- 엘리스 교육 프로그램 (2022)
