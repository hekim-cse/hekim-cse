<div align="center">

<img src="assets/engineering-header.svg" alt="HyungEun Kim | AI &amp; Software Engineering | Model, Service, Verify" width="100%" />

모델을 학습하고, 서비스로 연결하며, 결과를 검증합니다.

[Selected Projects](#selected-projects)　|　[Engineering Approach](#engineering-approach)　|　[Technical Skills](#technical-skills)　|　[Journey](#journey)

</div>

---

## About me

AI 모델의 결과를 API와 사용자 기능으로 연결하는 개발자입니다. 기능 구현에서 멈추지 않고, 어떤 조건에서 결과가 올바르게 동작하는지 확인하고 검증 기록을 남깁니다.

### Selected evidence

| **16 / 32** | **+6.83%p** | **50,517 / 0** |
| :--- | :--- | :--- |
| 전체 32개 중 상세 업무 16개의 서버 검증 적용 | 5-fold OOF, CatBoost 클래스 가중치 적용 전후 Balanced Accuracy 개선 | 모의 예측 적재 건수 / 동일 실행 재시도 추가 적재 건수 |
| [대화 상태 및 회귀 테스트](https://github.com/hekim-cse/maeumcall-ai-server) | [분류 모델 평가 기록](https://github.com/hekim-cse/student-health-risk-prediction) | [재구매 예측 및 저장](https://github.com/hekim-cse/pet-commerce-ai) |

## Selected Projects

### 01 / Conversational AI
**[AI 통화 연습 서비스](https://github.com/hekim-cse/maeumcall-ai-server)** — 1인 개발 및 고도화


- Flutter 앱과 FastAPI 서버를 연결한 졸업 프로젝트. 교내 소프트웨어융합대학 학술제 대상.

- LangGraph에서 모델의 행동 및 필드 추출과 서버의 상태 검증을 분리하고, 상세 업무 16개에 적용.

- 날짜 변경 시 이전 정보 초기화 흐름을 회귀 테스트로 기록. 별도 API 테스트에서 422 및 409 응답 확인.


### 02 / Data & ML Engineering
**[재구매 예측 및 결과 저장](https://github.com/hekim-cse/pet-commerce-ai)** — 22인 팀, AI 파트

- 주문 내역 전처리 및 구매 사건 변환, PostgreSQL 저장 로직 담당.
- 인프라 파트가 구성한 배치 환경에서 내부 모의 예측 결과 50,517건 적재. 동일 실행 재시도 추가 0건.
- 확률 평가에서 과소예측을 확인해 사용자 확률 공개 보류 판단을 기록. 내부 저장 검증과 모델 채택을 구분.

### 03 / Applied Machine Learning
**[학생 건강 위험도 분류](https://github.com/hekim-cse/student-health-risk-prediction)** — Kaggle 팀 합류 후 개인 실험

- 동일 전처리 및 5-fold OOF에서 CatBoost 클래스 가중치 적용: Balanced Accuracy 87.28% → 94.11%, Accuracy 96.69% → 95.36%.
- 별도 3-fold OOF에서 PyTorch MLP와 TabM 비교. 초기 후보 두 개의 추가 혼합 검증 결과에 따라 기존 조합 유지.

### 04 / API & Optimization
**[여행 일정 최적화](https://github.com/hekim-cse/chiwawa)** — 5인 팀, PM 및 AI 개발

- 날짜별 방문지 배정, Held-Karp 경로 최적화, 일정 계산 API 및 공통 DTO 담당.
- GitHub Actions 테스트 및 고정 평가 연동, Modal AI 서비스 배포 구성. 화면과 저장은 팀원 담당.

### 05 / ML & Search
**[로봇 배송 경로 최적화](https://github.com/hekim-cse/robot-delivery-route-optimization)** — 시뮬레이션 실험

- 탐색 알고리즘과 머신러닝 앙상블을 결합한 경로 최적화 정책 및 고정 Holdout 평가 기록.
- 실제 배송 운영 성과가 아닌 시뮬레이션 검증 결과로 구분.

### 06 / Constraint Optimization
**[개인화 식단 추천](https://github.com/hekim-cse/todays_ggini)** — 5인 팀, 팀장

- 검색된 메뉴 후보를 점수화하고 OR-Tools CP-SAT으로 예산 및 반복 조건을 반영한 식단 구성.
- FastAPI 연동과 알레르기 제외 조건 유지. 전체 검증 15개 사례에서 식단 생성, 품질 통과 7건 및 경고 8건.

## Engineering Approach

| 단계 | 개발할 때 확인하는 것 |
| :--- | :--- |
| **01. Define** | 문제와 입력 범위, 기대 결과를 구체화 |
| **02. Build** | 모델과 서비스의 역할을 구분하고 API 계약을 명확히 설계 |
| **03. Verify** | 동일 조건에서 비교하고 예외 및 실패 상황을 테스트 |
| **04. Document** | 검증 환경과 개인 기여, 한계를 기록해 이후 변경에도 확인 가능하도록 정리 |

## Technical Skills

| 분야 | 활용 기술 |
| :--- | :--- |
| Model & Data | Python, PyTorch, CatBoost, LightGBM, Pandas, NumPy, scikit-learn |
| AI Service | LLM, LangGraph, RAG, OR-Tools |
| Backend | FastAPI, Flask, PostgreSQL, SQL, Pydantic |
| Application | Flutter, Dart, JavaScript, Firebase |
| Collaboration & Delivery | Git, GitHub Actions, Docker, Modal |

## Journey

| 기간 | 경험 |
| :--- | :--- |
| 2024 | 학부연구생: 심박변이도 데이터 전처리, 분류 결과 평가 및 특징 분석. 대한전기학회 하계학술대회 제1저자 논문 공동 발표. |
| 2024 | 생성형 AI 해커톤 대상, 출석 앱 개발 경진대회 우수상 |
| 2025 | 전산팀 인턴: 서버 운영 현황 점검 및 조회 구조 분석, 개선안 제안 |
| 2025 | AI 통화 연습 서비스 1인 개발 및 교내 학술제 대상 |
| 2026 | 생성형 AI 교육, 모델 실험, 추천 및 경로 최적화, API 개발, 데이터 저장 검증 |

---

<sub>Selected work and evidence. 팀 프로젝트의 개인 담당 범위와 검증 환경은 각 저장소의 문서 및 코드에서 구분합니다.</sub>
