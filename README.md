# 🏠 머니 to 홈 (Money to Home)

> **내 자산·저축·대출로 살 수 있는 아파트를 지도에서 찾아 주는 내 집 마련 시뮬레이터**

### 🔗 바로 써 보기: https://money-to-home.onrender.com/

> 무료 서버라 한동안 접속이 없으면 잠듭니다. 첫 화면이 30~60초 늦게 뜰 수 있어요.

<p align="center">
  <img src="docs/screenshots/03_scenario.png" alt="아파트를 고르면 필요자금을 계산해 보여 주는 화면">
</p>

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.10.06 ~ 2026.10.21 (16일) |
| 인원 | 4명 (팀 프로젝트) |
| 내 역할 | **대출·계산 담당** (계산 모듈, 대출 상품, 시나리오, 마이페이지) · 팀장 직무대행 |
| 기술 | Python · FastAPI · SQLAlchemy · MariaDB/MySQL · HTML/CSS/JS · 카카오맵 API · pytest · Render |

### 📊 숫자로 보면

| 아파트 · 실거래 | REST API | DB 표 | 자동 테스트 | 기능 요구사항 |
| :---: | :---: | :---: | :---: | :---: |
| 1,055곳 · 17,268건 | 35개 | 10개 | 333개 | 159개 |

<br>

## 📌 어떤 서비스인가요?

"내 돈으로 어떤 집을 살 수 있을까?"를 숫자가 아니라 **지도**로 보여 주는 서비스입니다.

1. 연 소득, 보유자산, 월 저축액을 입력하고
2. 대출 상품(한국주택금융공사, 카카오뱅크)을 고르면
3. 광주 5개 구의 아파트가 지도 위에 **지금 가능 / 목표 기간 안에 가능 / 자금 부족** 세 가지로 표시되고
4. 아파트를 누르면 **부족한 돈, 필요한 월 저축액, 견딜 수 있는 집값 상승률**까지 계산해 보여 줍니다.

**그 밖의 기능**
- **회원 · 마이페이지**: 가입, 로그인, 비밀번호 변경, 탈퇴, 재무정보 3칸과 찜한 시나리오 조회·수정·삭제
- **지도 부가 기능**: 조건 검색(면적·평균가·준공 연도), 이름 검색, 지도 영역 검색, 구·동 경계, 로드뷰, 주변 시설과 도보 시간, 비슷한 아파트, 공유(링크·QR)

**지키는 원칙**
- 광주 5개 구의 최근 12개월 국토교통부 **아파트 실거래가**를 기준으로 계산합니다.
- 색을 구별하기 어려운 사람도 알아볼 수 있게 구분은 색과 모양을 함께 씁니다.
- 결과마다 "가정에 따른 추정치"라고 안내합니다. 집값이나 금리는 예측하지 않습니다.

<br>

## 🖥 화면

| 시작 화면 | 지도 탐색 |
| :---: | :---: |
| <img src="docs/screenshots/01_start.png" alt="시작 화면"> | <img src="docs/screenshots/02_map.png" alt="지도 탐색 화면"> |
| 서비스 흐름 안내, 로그인 없이 시작 가능 | 광주 아파트 1,055곳을 구별로 묶어 표시하고, 왼쪽 목록에서 지금 가능 / 기간 내 가능 / 자금 부족 개수를 바로 확인 |
| **시나리오 (내 담당)** | **찜한 시나리오 (내 담당)** |
| <img src="docs/screenshots/03_scenario.png" alt="시나리오 화면"> | <img src="docs/screenshots/04_saved.png" alt="찜한 시나리오 화면"> |
| 아파트를 고르면 여유·부족자금, 누적 저축액, 허용 상승률을 계산해 보여 줌 | 마음에 드는 결과를 찜해 두고 재무정보별로 모아 보기 |

<br>

## 🙋‍♀️ 내가 맡은 일

기능 하나를 **화면 → API → DB → 테스트**까지 한 사람이 끝까지 맡는 방식이었습니다.

| 기능 | 한 일 |
| --- | --- |
| **계산 모듈** | 서비스의 모든 금액 계산을 [`calc.py`](backend/services/calc.py) 한 파일에 모음 — 누적 저축액, 예상 대출금액, 원리금균등 월 상환액, 목표 가능 가격, 3단계 구분, 부족자금, 필요 월 저축액, 허용 상승률 |
| **계산 테스트** | 손으로 계산한 사례와 비교하는 pytest 테스트 작성 ([`test_calc.py`](tests/test_calc.py)) |
| **대출 상품** | 대출 상품 두 개의 실제 조건을 조사해 DB에 넣고, 대출 계산 API와 상품 선택 화면 구현 |
| **시나리오(결과)** | 고른 아파트의 필요자금·부족/여유자금을 보여 주는 API와 화면 |
| **마이페이지 · 찜** | 재무정보를 3칸까지 두고 비교할 수 있게 확장하고, 마음에 드는 시나리오를 찜해 조회·수정·삭제하는 기능 구현 |
| **팀장 직무대행** | 팀장 몫이던 행정구역 경계선 표시, 넓은 화면(1200px 이상) 반응형 배치 진행 |

<br>

## 💡 고민하고 해결한 것

**1. 돈 계산에서 소수점 오차 없애기**
대출 비율 `0.7`을 그대로 곱하면 컴퓨터 안에서는 `0.6999…`가 되어 1원씩 틀어질 수 있습니다.
→ 비율과 금리를 `Decimal`로 바꿔 계산하고, 항목마다 정해진 규칙(대출금액은 버림, 월 상환액은 반올림, 필요 월 저축액은 올림)으로 끝자리를 처리했습니다.

**2. 계산식을 한 곳에만 두기**
같은 계산이 화면과 서버 여러 곳에 흩어지면 하나만 고쳐도 결과가 서로 달라집니다.
→ 계산식은 `calc.py`에만 두고, 이 파일은 DB를 모르고 숫자만 받아 숫자를 돌려주게 만들었습니다. 덕분에 **DB 없이 계산만 따로 테스트**할 수 있었고, 다른 팀원의 아파트 찾기 기능도 같은 함수를 불러 씁니다.

**3. 화면이 보낸 숫자를 믿지 않기**
결과를 저장할 때 화면이 보낸 금액을 그대로 저장하면 조작된 값이 들어갈 수 있습니다.
→ 서버가 시나리오와 같은 함수로 **다시 계산해서** 저장하고, 다른 회원의 결과는 조회할 수 없게(404) 막았습니다.

<!-- TODO: 직접 겪은 어려움(예: 브랜치 충돌, 팀장 대행하며 조율한 일)이 있으면 하나 더 써 보세요 -->

<br>

## 🛠 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | MariaDB 11.4 (로컬), MySQL 8 (배포, Aiven) |
| Frontend | HTML, CSS, JavaScript |
| Data | Pandas, 국토교통부 실거래가 · 버스정류장, 건축물대장, 카카오 로컬 API |
| Map | 카카오맵 JS SDK (지도, 경계, 로드뷰) |
| 배포 | Render (서버), Aiven (DB) |
| Test · 협업 | pytest, Git · GitHub (PR 검토) |

<br>

## 📂 설계 문서

개발 전에 기획부터 설계까지 문서로 먼저 정하고 그대로 만들었습니다.

| 문서 | 내용 |
| --- | --- |
| [설계 문서 요약](docs/00_summary.md) | 처음 보는 사람을 위한 전체 요약 |
| [요구사항 명세서](docs/02_requirements.md) | 기능 요구사항 159개, MoSCoW 우선순위 |
| [화면 설계서](docs/03_ui_design.md) · [와이어프레임](docs/03_ui_design_wireframe.md) | 와이어프레임 110장 (예외 화면 포함) |
| [DB 설계서](docs/04_database_design.md) | 표와 관계도(ERD), 칸 정의 |
| [API 명세서](docs/05_api_spec.md) | REST API, 공통 규칙, 화면과 API의 대응 |
| [아키텍처](docs/06_architecture.md) | 전체 구성, 폴더 구조 |

<br>

## 🤝 협업 방식

- `main` / `develop` / `feature/*` 브랜치 전략, PR은 팀원 1명 이상 승인 후 머지
- 커밋 메시지 규칙 `feat:`, `fix:`, `docs:` 사용
- 담당 파일을 나눠 충돌을 줄이고, 다른 사람 파일은 담당자에게 먼저 말한 뒤 수정

<br>

## 👥 팀원

| 이름 | 역할 | GitHub |
| --- | --- | --- |
| 김해원 | 팀장 · 입력과 공통 (재무정보, 저축 계획, 문서, 통합) | [KHW1003](https://github.com/KHW1003) |
| 김목산 | 자료와 탐색 (실거래 자료 적재, 아파트 찾기, 목록) | [kimmoksan](https://github.com/kimmoksan) |
| **박채은** | **대출과 계산 (계산 모듈, 대출상품, 시나리오, 마이페이지)** | [park-chaeeun](https://github.com/park-chaeeun) |
| 안세환 | 지도와 아파트 창 (좌표 변환, 지도, 아래 창, 아파트 정보) | [sehwan-An](https://github.com/sehwan-An) |

<br>

<details>
<summary><b>▶ 직접 실행해 보기</b></summary>

1. `.env.example`을 복사해 `.env`를 만들고 값을 채웁니다.
2. MariaDB 11.4에서 `db/schema.sql`, `db/seed_loan_products.sql`을 차례로 실행합니다.
3. 가상 환경을 만들고 라이브러리를 설치합니다.
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. 저장소에 든 자료를 DB에 넣습니다.
   ```
   python data/load_trades.py data/collected
   python data/load_supply_area.py
   python data/geocode.py --from-file data/geocoded.csv
   python data/load_households.py --from-file data/households.csv
   python data/load_facilities.py --from-file data/facilities.csv
   ```
5. 서버를 켜고 `http://localhost:8000`을 엽니다.
   ```
   uvicorn backend.main:app --reload --port 8000
   ```
6. 테스트는 `pytest`로 돌립니다.

자세한 순서는 [개발 환경 맞추기](docs/setup_guide.md)에 있습니다.
</details>
