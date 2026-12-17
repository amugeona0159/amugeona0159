# 김건우 (Kim Geonwoo)

**예측과 계산이 실제로 맞는지 재 보고, 잰 결과만 화면에 올리는 개발자**

| 27,664판 | 23 / 24 | 3개 |
|---|---|---|
| 예측 밴드를 과거 데이터로 채점한 횟수 (적중률 82.2%) | 천문 계산 절기가 공개 만세력과 1분 이내로 일치 | 기획부터 배포까지 직접 끌고 간 서비스·게임 |

- GitHub: [amugeona0159](https://github.com/amugeona0159)
- 배포: [gallida.com](https://gallida.com) · [Voyager Atelier 플레이](https://amugeona0159.github.io)

## 강점

| 강점 | 근거 |
|---|---|
| 결과를 검증하고 한계까지 적는다 | market-lens: 모델이 기준선을 못 넘으면 쓰지 않고, 그 사실을 화면에 표시 |
| 정답지가 없는 문제에 비교 기준을 만든다 | 사주: 유파마다 갈리는 8개 자리를 양쪽으로 계산해 답이 바뀌는지 확인 |
| 만든 것을 배포까지 가져간다 | gallida.com 운영, 졸업작품 웹 배포, 증강 알까기 스팀 출시 준비 |

## 기술 스택

| 구분 | 기술 | 연결 프로젝트 |
|---|---|---|
| 주력 | TypeScript, React, Vite | 사주, Voyager Atelier, market-lens 화면 |
| 주력 | Python, FastAPI, pandas | market-lens |
| 경험 | scikit-learn, LightGBM | market-lens 분위수 예측 |
| 경험 | Cloudflare Workers, GitHub Actions | 사주 배포, market-lens 야간 학습 |
| 경험 | Phaser 3, Zustand, Prisma | Voyager Atelier |
| 경험 | Godot 4 (GDScript) | 증강 알까기 |

## 프로젝트

### 1. market-lens — 차트 분석·예측 도구

> 개인 프로젝트 · 2026.08 ~ 진행 중 · Python, FastAPI, pandas, LightGBM, React, GitHub Actions
> [저장소](https://github.com/amugeona0159/stock-btc)

![차트](https://raw.githubusercontent.com/amugeona0159/stock-btc/main/screenshots/chart-wide.png)

| 항목 | 내용 |
|---|---|
| 문제 | 차트 예측 도구는 "오를 것 같다"는 한 줄만 보여 주고, 그 예측이 과거에 얼마나 맞았는지는 알려 주지 않는다 |
| 내 역할 | 기획, 데이터 수집, 분석 엔진, 예측 모델, 화면까지 전부 (개인 프로젝트) |
| 선택 이유 | 방향을 맞히는 모델 대신 "얼마나 움직일까"를 중심에 둠. 채점해 보니 방향 적중은 55.0%에 그쳤지만 변동 폭 밴드는 믿을 만했기 때문 |
| 결과 | 27,664판 채점에서 80% 밴드 적중률 82.2%. 지표 35종, 시그널 규칙 14개, 유사 구간 검색(z-정규화 + DTW), 이벤트 스터디 구현 |
| 검증·한계 | 단순·변동성 기준선 2개와 비교해 변동성 기준선을 못 넘으면 모델을 쓰지 않음. 매일 새 데이터로 재학습한 도전자가 마진 이상 이길 때만 교체 |
| 키워드 | 시계열, 분위수 예측, 워크포워드 검증, 컨포멀 보정, FastAPI, 웹소켓 |

**직무 연관성**
- 예측 모델을 기준선과 비교하고 검증 → 모델 성능 평가·개선
- 수집부터 API, 화면까지 한 흐름으로 구성 → 데이터 파이프라인과 AI 서비스 개발
- 자연어 질문을 조건으로 해석하고 해석 결과를 사용자가 고칠 수 있게 함 → LLM 연동과 결과 검증

### 2. 사주 (gallida.com) — 명식 계산·풀이 웹 서비스

> 개인 프로젝트 · 2026.03 ~ 진행 중 · TypeScript, React, Vite, Tailwind CSS, Cloudflare Workers
> [서비스](https://gallida.com)

| 항목 | 내용 |
|---|---|
| 문제 | 사주 프로그램은 만세력마다 결과가 달라도 사용자가 확인할 방법이 없다 |
| 내 역할 | 계산 엔진, 풀이 생성, 화면, 배포까지 전부 (개인 프로젝트) |
| 선택 이유 | 절기 표를 손으로 넣는 대신 태양 황경을 천문 계산으로 구함. 표는 출처마다 다르고 틀려도 검증할 수 없기 때문 |
| 결과 | 2025년 24절기 중 23개가 공개 만세력과 1분 이내 일치. 옛 표준시·서머타임·진태양시 보정, 시·군 단위 출생지 반영 |
| 검증·한계 | 유파에 따라 갈리는 8개 자리를 양쪽으로 계산해 실제로 답이 바뀌는 경우만 경고. 직접 만든 무게표는 경계에서 10%p 이상 떨어지면 고전 조합표와 98% 넘게 일치했지만, 3%p 안쪽에서는 열에 넷꼴로 어긋나 단정하지 않도록 처리 |
| 키워드 | TypeScript, 도메인 로직 설계, 테스트, 서버리스, 정적 배포 |

**직무 연관성**
- 계산 결과를 외부 기준과 맞춰 보는 테스트 작성 → 테스트 기반 품질 관리
- 풀이 생성을 서버(Workers)로 옮겨 유료 구간을 분리 → API 설계와 서버리스 운영

### 3. Voyager Atelier — 브라우저 몬스터 수집 RPG (졸업작품)

> 2인 팀 · 2026.03 ~ 2026.09 · React 19, TypeScript, Phaser 3, Zustand, Vite, Prisma
> [플레이](https://amugeona0159.github.io) · [저장소](https://github.com/peeta0126/monster-rpg)

![탑 전투](https://raw.githubusercontent.com/peeta0126/monster-rpg/main/design/visual.spec.ts-snapshots/battle-win32.png)

마을에서 준비하고, 탑에서 전투하고, 숲에서 몬스터와 재료를 모으는 브라우저 RPG입니다. 졸업작품 전시회에 출품했습니다.

| 항목 | 내용 |
|---|---|
| 내 역할 | 턴제 전투 엔진(데미지·명중·타입 상성, 레벨업), 계정·세이브 서버, 관리자 페이지, 밸런스 시뮬레이션 |
| 결과 | 졸업작품 전시회 출품, 웹 배포. 몬스터 12종, 보스 4종, 기기 간 세이브 동기화 |
| 검증 | 전투·세이브 동기화·엔딩 흐름을 E2E 테스트로 확인하고, 시뮬레이터로 밸런스를 측정 |
| 키워드 | React, 상태 관리, 게임 로직, REST API, E2E 테스트 |

### 4. 증강 알까기 — 2인 대전 물리 게임

> 3인 팀 · 2026.10 ~ 진행 중 · Godot 4, GDScript, GD-Sync
> [팀 저장소](https://github.com/peeta0126/AugmentAlkkagi)

![로컬 대전](https://raw.githubusercontent.com/peeta0126/AugmentAlkkagi/main/docs/images/local-game.png)

알까기에 라운드마다 고르는 증강 22종을 붙인 로컬·온라인 대전 게임입니다. 스팀 출시를 준비하고 있습니다.

| 항목 | 내용 |
|---|---|
| 내 역할 | 증강 이펙트 연출, 증강 카드·안내 문구 등 UI 가독성 개선, 온라인 배치 동기화 보정, 밸런스 점검 도구 |
| 키워드 | Godot, GDScript, 물리 시뮬레이션, 네트워크 동기화 |

## 학력·교육

- 컴퓨터공학과 졸업
- KT 에이블스쿨 10기 AI 개발자 트랙 (2026)
- 엘리스 연계 교육 프로그램 (2022)
