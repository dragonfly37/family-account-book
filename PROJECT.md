# 가족 가계부 프로젝트

> 마지막 업데이트: 2026-12-03 (결제수단·부담자 2축 개편)

---

## 목적

가족 공용 지출을 실시간으로 기록·분석하는 모바일 최적화 웹 가계부.
- 쿠팡, 배달, 외식 등 카테고리별 지출 추적
- 결제수단(누구 돈으로 냈나) × 부담자(누구 지출인가)로 정산 자동 관리
- 아이(나윤) 관련 지출 별도 추적
- Google Sheets를 DB로, GAS를 백엔드 API로 사용 (서버 비용 0원)

---

## 접근 URL

| 항목 | URL |
|---|---|
| 웹 가계부 (GitHub Pages) | https://dragonfly37.github.io/family-account-book/ |
| GitHub 레포 | https://github.com/dragonfly37/family-account-book |
| Google Spreadsheet | https://docs.google.com/spreadsheets/d/1hqF4oJD6kAZ8hX5czrVZ_hiMIhxQC5d4nFjhKyrUAZA/edit |
| Google Apps Script | https://script.google.com/u/0/home/projects/15kCzY8WxbVaaKIJH5B-NULgWYQ6kqDV66kcPma_Wvl2lf2WZnErSL3Ct/edit |
| GAS 웹앱 API | https://script.google.com/macros/s/AKfycbzULYB6GX8XAdkow6xCEQoVXmwitKGShSC7Ly4sB38ViTQBNTJHyxmV_hBYdaBa4ixx/exec |

---

## 로컬 파일 구조

```
/Users/jeongyong/workspace/home_calculator/
└── family-account-book/          ← git repo (dragonfly37/family-account-book)
    ├── index.html                ← 전체 앱 (단일 파일, ~1700줄)
    └── PROJECT.md                ← 이 문서
```

### index.html 구조

```
index.html
├── <head>
│   ├── Tailwind CSS (CDN)
│   ├── Chart.js (CDN)
│   ├── Noto Sans KR (Google Fonts)
│   └── <style> 커스텀 CSS
│
├── <body> .app-wrap (max-width: 430px, 모바일 최적화)
│   ├── TAB: 홈 (tab-home)
│   │   ├── 헤더 (월 선택, 날짜 표시)
│   │   ├── 대시보드 카드 (총지출, 미정산, 주간 차트)
│   │   ├── 필터 칩 (결제수단·부담자·카테고리·구매처·정산)
│   │   └── 거래 목록 (수정/삭제 버튼)
│   │
│   ├── TAB: 기록 추가 (tab-add)
│   │   └── 폼 (날짜, 금액, 결제수단, 부담자, 카테고리, 구매처, 항목, 정산상태[자동])
│   │
│   ├── TAB: 전체 목록 (tab-list)
│   │   └── 날짜 역순 전체 리스트
│   │
│   ├── TAB: 분석 (tab-analysis)
│   │   ├── 월별 지출 요약
│   │   ├── 예산 vs 실제 Gap
│   │   ├── 카테고리별 차트
│   │   └── [스프레드시트 분석 업데이트] 버튼
│   │
│   ├── <nav> 하단 네비게이션 (홈/기록/목록/분석)
│   └── <div id="toast"> 저장완료 팝업
│
└── <script>
    ├── const API_URL = "https://script.google.com/macros/s/.../exec"
    ├── loadData()           ← GAS에서 전체 데이터 fetch
    ├── applyFilters()       ← 필터 적용 후 렌더
    ├── renderDashboard()    ← 홈 대시보드
    ├── renderRecords()      ← 거래 목록
    ├── renderAnalysis()     ← 분석 탭
    ├── computeSettlement()  ← 결제수단 × 부담자 → 정산 (Code.gs computeSettlement_와 같은 규칙)
    ├── refreshDerivedFields() ← 부담자 기본값·정산 자동 채움
    ├── startEdit(id)        ← 수정 모드 진입
    ├── handleWebAction()    ← 저장/수정/삭제 (GET+payload 방식)
    ├── showToast(msg)       ← 저장완료 토스트
    └── triggerAnalysisUpdate() ← 스프레드시트 분석 갱신
```

---

## Google Spreadsheet 구조

**스프레드시트 ID:** `1hqF4oJD6kAZ8hX5czrVZ_hiMIhxQC5d4nFjhKyrUAZA`

### 시트 목록

| 시트명 | 용도 |
|---|---|
| **대시보드** | 핵심만: KPI 4개, 월별 생활비 vs 예산 차트·표, 카테고리 요약(스파크라인), 큰 지출 TOP 5. L2에서 기준 월 선택(비우면 자동) |
| **추이** | 카테고리 × 월 금액표, 1월부터 누적표, 결제자·부담자별 표 + 누적 스택 막대·누적 꺾은선 차트. C4에서 범위(전체/공동 부담만) |
| **브릿지** | 시작 월·비교 월을 골라 카테고리별 증감표 + 워터폴 차트, 아래에 12개월 추이표(선택한 두 달 노란색) |
| **구매처** | Store(H열) 분석 — 올해 공동 지출 상위 16곳 자동 목록: 기준 월 금액·건수·건당 평균·3개월 평균 대비·올해 누적·비중·추이 스파크라인, 월별 쌓은 막대 차트, 월별 금액표·건수표, 구매처×카테고리 표, 요일별 패턴, 맨 아래 **구매처별 상세 내역**(C118에서 구매처, F118에서 기간[올해 전체/기준 월] 고르면 날짜·품목·금액·카테고리·결제수단·메모를 금액 큰 순으로). 공동 부담만. 상세 내역 C118은 아무 구매처나 고르거나 입력 |
| **품목** | Item(H열) 기준 분석: C5에서 품목 고르기(목록=오른쪽 '자주 사는 품목', 직접 입력도 됨), G5 찾는 방식(정확히 같음/포함). 올해 총액·횟수·월평균·1회 평균·첫/마지막 구매·평균 구매 간격·다음 구매 예상, 월별 금액·횟수표 + 차트, 구매 내역(최신순). 오른쪽에 올해 3번 이상 산 품목 표. 공동 부담만 |
| **정산·점검** | 송금 대기 요약·목록(오래된 순) + 데이터 점검 12항목 (0이면 정상) |
| **Data** | 거래 원장 (메인 데이터) |
| **카드내역_검토** | 카드 명세서 검토용. 반영 체크 후 S1 버튼 → 체크된 행 Data로, 나머지 삭제 (탭·헤더 유지) |
| **설정** | 기준 월 계산, 월 생활비 예산, 카테고리별 생활비 포함 여부(Y/N)·월 예산. 모든 분석 탭이 여기를 참조 |
| **Entity** | 드롭다운 기준값 목록 |
| **변경 기록** | 데이터 정리·규칙 변경 기록 (옛 '점검·정리 내역') |
| 숨김: **무결성체크** | checkDataIntegrity() 결과 (행 번호 포함) |
| 숨김: **Data_백업_…** 2개 | 2026-12-03 개편 전 Data 백업 |

- 분석 탭은 전부 **수식**이라 데이터가 바뀌면 바로 갱신됨 (예전 Analysis·01~04 탭과 GAS 재작성 방식은 2026-12-07에 삭제).
- 수식은 이름 범위를 씀: Data 열 `D_ID, D_MONTH, D_DATE, D_USER, D_CLASS, D_CAT, D_SUB, D_ITEM, D_AMT, D_ST, D_CLOSED, D_MEMO`, Store `D_STORE`, 설정 `CFG_MONTH, CFG_PREV, CFG_PREV3, CFG_YEAR, CFG_MONTHS, CFG_BUDGET, CFG_CATS, CFG_LIVING, CFG_CATBUDGET, LIVING_CATS` 등.
- 차트 원본: 추이 숨김 열 S:AH(TRANSPOSE 보조표), 브릿지 숨김 열 P:R(워터폴 데이터), 구매처 숨김 열 S:AJ(S7 상위 16곳 목록, S46 TRANSPOSE 보조표).
- 기준 월 자동 = 입력이 10건 이상인 가장 최근 월 (설정 B8에서 바꿈).

### Data 시트 컬럼 구조 (2026-12-10 H Store 추가)

| 열 | 컬럼명 | 형식 | 설명 |
|---|---|---|---|
| A | ID | 숫자 13자리 | **자동 입력·잠금** (회색). 밀리초 timestamp, 스크립트가 채움 |
| B | Month | 텍스트 `YYYY-MM` | **자동 입력·잠금** (회색). Date에서 계산 |
| C | Date | 텍스트 `YYYY-MM-DD` | 지출 날짜 |
| D | User | 드롭다운 | **부담자** (누구 지출인가): 공동 / 초딩 / 밴드 / 송도(밴드 부모님, 밴드 부담) |
| E | Class | 드롭다운 | **결제수단** (누구 돈으로 냈나) |
| F | Category | 드롭다운 | 카테고리 |
| G | SubCategory | 드롭다운 | **종류** (온라인 쇼핑·배달·식당/카페·편의점…) |
| H | Store | 텍스트 (목록 제안) | **구매처** (쿠팡·쿠팡이츠·메가커피·이마트…). 모르면 비움 |
| I | Item | 텍스트 | **품목** (무엇을 샀나). 가게만 알면 비움 |
| J | Amount | 숫자 | 금액 (원) |
| K | Settlement | 드롭다운 | 정산 상태 (결제수단 × 부담자로 결정, 아래 규칙) |
| L | Closed | 드롭다운 | `마감` / `진행 중` |
| M | memo | 텍스트 | 메모 (예전 Account 열의 통장명 36건도 여기로 옮김) |

- A·B열은 보호 범위(소유자만 편집). 다른 편집자가 Date를 입력해도 채워지도록 편집 트리거는 설치형 `onEditInstalled`(소유자 권한)로 동작.
- 스크립트의 열 위치는 Code.gs의 `COLN`(1부터)/`COLI`(0부터) 한 곳에서 관리. 웹앱은 헤더 이름으로 읽어 열 순서와 무관.

### 정산 규칙 (2026-12-07~)

- **낸 쪽** = 개인카드면 카드 주인(초딩카드→초딩, 밴드카드→밴드), 그 외(공용카드·공용계좌·온누리·현금)는 공용
- **부담하는 쪽** = 공동→공용, 초딩→초딩, 밴드→밴드
- **송도**(밴드 부모님)는 결제수단과 상관없이 항상 **밴드→공용 송금 대기** (부모님이 밴드에게 현금으로 주면 밴드가 공용에 보냄)
- 같으면 `공용 지출`(공용) / `정산 없음`(개인), 다르면 **`부담하는 쪽→낸 쪽 송금 대기`** → 보내면 `… 송금 완료`

| 결제수단 | 부담자 | 정산 |
|---|---|---|
| 공용 수단 | 공동 | 공용 지출 |
| 공용 수단 | 초딩 / 밴드 | 초딩→공용 / 밴드→공용 송금 대기 |
| (아무 수단) | 송도 | 밴드→공용 송금 대기 |
| 초딩카드 / 밴드카드 | 공동 | 공용→초딩 / 공용→밴드 송금 대기 |
| 밴드카드 | 밴드 | 정산 없음 |
| 초딩카드 | 밴드 | 밴드→초딩 송금 대기 (반대도 같은 방식) |

- 부담자 기본값은 공동. 개인카드 + `8. 개인 사용`이면 카드 주인.
- 기존 값과 정산 방향이 같으면 완료 여부(송금 완료 등)를 유지하고, 방향이 바뀔 때만 미완료 값으로 바꿈.
- 송금 대기 건은 마감으로 두지 않음.
- 결제자(누가 냈나) = 개인카드면 카드 주인, 그 외는 공용. 추이 탭 결제자·부담자 표, 웹앱 분석 탭에 표시.
- **대시보드·추이·브릿지·웹앱 분석은 부담자가 공동인 지출만** 봄. 초딩·밴드·송도는 공용카드로 부득이하게 낸 개인 사용이라 분석에서 뺌 (추이 맨 아래와 웹앱 결제수단 섹션에 '참고'로만 표시). 순수 지출은 `10. 저축/투자`도 뺌.
- 정산 색: 공용→초딩 분홍 · 초딩→공용 주황 · 공용→밴드 파랑 · 밴드→공용 초록 · 초딩↔밴드 보라. 송금 대기 = 진한 배경·굵게, 송금 완료 = 옅게. 정산 없음 = 회색 (Data J열, 정산·점검 목록, 카드내역_검토, 웹앱 뱃지).
- 시트에서 결제수단이나 부담자를 바꾸면 onEditInstalled가 정산을 규칙대로 다시 맞춤 (같은 방향이면 송금 완료 등 기존 값 유지). 예: 부담자를 송도로 바꾸면 밴드→공용 송금 대기.
- 2026-12-07에 옛 이름(공용→개인 / 개인→공용) 422건을 새 이름으로 바꿈. 규칙과 안 맞던 9건 중 송도 쿠팡이츠·물회 4건은 부담자 송도로, 4건(유산균·분유·꼬꼬맘·자전거 안장)은 공용 지출로 두고 memo에 옛 값을 남김.

### Entity 시트 드롭다운 값

Entity 열: A=Class(결제수단), B=Category, C=SubCategory(종류), D=Settlement, E=Closed, F=User(부담자), G=부담자 설명, H=Store(구매처 목록, **수식**: Data H열에 나온 구매처를 많이 쓴 순으로 자동 정리 → 새 구매처를 써도 빨간 경고 없음. 직접 고치지 말 것)

**Class (결제수단):**
- 초딩카드, 밴드카드, 공용카드, 공용계좌, 온누리, 현금

**Category (14개):**
- 1. 식자재 / 2. 생필품 / 3. 외식/커피 / 4. 쇼핑 / 5. 기타
- 6. 주유/차량 / 7. 문화 / 8. 개인 사용 / 9. 경조사/세금/공과금
- 10. 저축/투자 / 11. 여행/가족 / 12. 병원/약국 / 13. 1회성(가구,비품) / 14. 나윤

**Settlement (정산 상태):**
- 공용 지출, 공용→초딩 / 공용→밴드 / 초딩→공용 / 밴드→공용 / 초딩→밴드 / 밴드→초딩 각각 송금 대기·송금 완료, 정산 없음 (Code.gs `allSettlementValues_()`)

**SubCategory (종류):**
- 온라인 쇼핑, 배달, 식당/카페, 편의점, 마트, 오프라인 쇼핑, 중고거래, 병원/약국, 오프라인 서비스, 가족행사/경조사, 여행/숙박, 문화/여가, 주유/교통, 세금/공과금/보험, 구독/멤버십, 저축/충전, 계좌이체/현금, 기타 (2026-12-10 6개 추가)
- 기준: 오프라인 쇼핑 = 백화점·쇼핑몰·옷가게·다이소 등 매장에서 산 물건 / 오프라인 서비스 = 마사지·사진관·차량 정비·산후조리 등 사람에게 받는 서비스 / 가족행사/경조사 = 돌잔치·백일·어버이날·축의·선물 / 여행/숙박 = 호텔·리조트·휴게소 / 문화/여가 = 공연·전시·노래방·로또 / 저축/충전 = 적금·온누리 충전처럼 돈을 옮긴 것

**구매처·품목 쓰는 법:** 구매처 = 가게/앱 이름(쿠팡, 쿠팡이츠, 배민, 메가커피, GS25, CU, 이마트24 …), 품목 = 산 물건(분유, 기저귀 …). 같은 가게·물건은 같은 이름으로. 브랜드·'쿠팡-'·'나윤' 같은 앞말은 품목에 붙이지 않음.

**User (부담자):** 공동, 초딩, 밴드, 송도

---

## Google Apps Script 구조

**스크립트 ID:** `15kCzY8WxbVaaKIJH5B-NULgWYQ6kqDV66kcPma_Wvl2lf2WZnErSL3Ct`

### 파일 목록

```
Apps Script 프로젝트
├── appsscript.json       ← 설정 (timezone: Asia/Seoul, webapp: ANYONE_ANONYMOUS)
├── Code.gs               ← 메인 API (doGet, doPost, handleWebAction, onEdit)
├── analysis.gs           ← onOpen 메뉴, updateAnalysis(=무결성 검사만). 옛 Analysis 작성 코드는 남아 있으나 호출 안 함
├── analysis_ext.gs       ← (미사용) 옛 01~04 탭 갱신 코드
├── date fix.gs           ← 날짜 KST 교정 유틸 (fixExistingDates)
└── apply_validation.gs   ← 드롭다운 유효성 복사 (applyValidationToLastRow)
```

### Code.gs 주요 함수

| 함수 | 용도 |
|---|---|
| `doGet(e)` | GET 요청 처리. payload 파라미터 있으면 handleWebAction 위임, 없으면 전체 데이터 반환 |
| `handleWebAction(payload)` | CORS 우회용 GET 기반 액션 처리 (create/update/delete/updateAnalysis) |
| `doPost(e)` | POST 요청 처리 (현재 CORS 문제로 미사용, GET 방식 사용 중) |
| `installEditTrigger()` | 설치형 편집 트리거(onEditInstalled) 생성. 한 번만 실행 (2026-12-03 실행함) |
| `onEditInstalled(e)` | 시트 편집 시 트리거(소유자 권한): 카드내역_검토 S1 버튼, Data ID 자동생성, Date/Month 정규화, D·M열 입력 시 빈 부담자(공동)·정산 자동 채움 |
| `computeSettlement_(method, user, current)` | 결제수단 × 부담자 → 정산. 웹앱이 정산을 비워 보내면 이 값으로 저장 |
| `checkDataIntegrity()` | ID/Date/Month + 결제수단·부담자 빈칸/목록 외 값, 정산 불일치, 미정산인데 마감 → '무결성체크' 시트 |
| `setupAllValidations()` | ID/Date/Month 검증 + D·E·F·I·J·M열 드롭다운 재설정 |
| `getMonthFromDate(dateVal)` | Date → `YYYY-MM` 텍스트 변환 |
| `getDateStr(dateVal)` | Date → `YYYY-MM-DD` 텍스트 변환 |
| `addMonthColumn()` | [1회성] Month 컬럼 삽입 + 기존 데이터 채우기 |
| `fixDateColumns()` | [1회성] Date/Month 컬럼 표시형식 통일 |
| `fillMissingIds()` | [1회성] ID 없는 행에 ID 채우기 |
| `applyCardReview()` | 카드내역_검토의 체크된 행을 Data에 추가하고 검토 탭 내용 비움 (필수값 빠지면 전체 중단) |

### analysis.gs 주요 함수

| 함수 | 용도 |
|---|---|
| `updateAnalysis()` | 웹앱 버튼용. 지금은 `checkDataIntegrity()`만 실행 |
| `onOpen()` | 📊 가계부 메뉴: 입력 웹앱 열기, 카드내역 검토 → Data 반영, 데이터 무결성 검사, 유효성 검사 재설정, 빈 ID 채우기, 날짜 교정 |

### GAS API 통신 방식

```
웹페이지(GitHub Pages) → GAS 웹앱 API (GET + ?payload=JSON)
                          ↓
                    doGet() → handleWebAction()
                          ↓
                    Google Spreadsheet (Data 시트)
```

**CORS 우회 이유:** `script.google.com` → `script.googleusercontent.com` 리다이렉트 과정에서 POST CORS 차단 발생. GET 방식으로 우회하여 해결.

---

## 예산 설정

| 항목 | 내용 |
|---|---|
| 예산 대상 카테고리 | 1~7번 (식자재, 생필품, 외식/커피, 쇼핑, 기타, 주유/차량, 문화) |
| 1월 목표 | ₩1,200,000 |
| 2월~ 목표 | ₩750,000/월 |
| 집계 대상 | 1~7번 카테고리 중 **부담자 공동**인 지출 (개인 부담은 제외) |

---

## 진행 이력 (2026-05-12)

### 배경
- 원본 프로젝트가 회사 Google 계정에 연동되어 있었음
- 회사 계정 GAS 웹앱 URL이 개인 계정에서 접근 불가 → 수정 버튼 미반영 문제
- 개인 계정으로 GAS 사본 생성 후 새로 배포

### 완료 작업

#### 1. GAS 버그 수정 (Code.gs)
- `doPost`의 `payload.action` → `body.action` 변수명 오류 수정
- `handleWebAction` update/create: `payload.Closed === 'Yes'` (boolean) → `payload.Closed` (문자열) 수정

#### 2. GitHub 연동 업데이트
- `index.html` `API_URL` 구 URL → 새 개인 계정 GAS 웹앱 URL로 교체
- `dragonfly37/family-account-book` 레포에 푸시

#### 3. UI 개선
- 수정/저장 완료 토스트 팝업 추가 (`showToast()`, 2초 자동 사라짐)
- 저장 후 홈 화면 로딩 스피너 제거 (`loadData(silent=true)`)

#### 4. Month 컬럼 추가
- Data 시트 C열에 `Month` 컬럼 추가 (`YYYY-MM` 텍스트 형식)
- 기존 데이터 소급 적용용 `addMonthColumn()` 함수 작성
- 날짜 형식 통일용 `fixDateColumns()` 함수 작성
- GAS 컬럼 인덱스 전체 업데이트 (D열~로 기존 컬럼 이동)
- `onEdit` 중복 버그 수정: Code.gs와 analysis.gs 두 곳에 `onEdit` 존재 → Code.gs 하나로 통합

### 남은 작업

- [ ] `fixDateColumns()` GAS 에디터에서 실행 → Date/Month 컬럼 형식 통일
- [ ] Analysis 시트 체크박스 클릭 → `updateAnalysis()` 정상 동작 확인
- [ ] 신규 데이터 입력 시 Month 자동 채움 확인

---

## 진행 이력 (2026-12-03) — 결제수단·부담자 2축 개편

- Data D열(Class)을 결제수단으로, M열(User)을 부담자로 의미 통일. '제외(개인/저축/이자)'·'기타' 분류 폐지
- I열 정산을 결제수단 × 부담자 규칙으로 재계산 (과거 21건 변경). 변경 전 Data는 숨김 탭 `Data_백업_20261203`
- 대시보드: 생활비·순수 지출을 공동 부담 기준으로, 결제수단별·부담자별 표, R39 정산 불일치 점검
- Code.gs: computeSettlement_, onEdit 자동 채움, 무결성 검사 확장, API에 SubCategory/SettlementStatus 키 추가 (옛 키 Settlement/Closed는 호환용으로 유지)
- analysis.gs / analysis_ext.gs: '제외' 대신 부담자 공동 기준
- 웹앱 배포: 버전 7 (URL 동일)
- index.html: 결제수단 → 부담자 → 카테고리 입력, 정산 자동 계산, 부담자 필터·🙋 배지
- 확인 필요 건은 스프레드시트 '점검·정리 내역' 탭 맨 아래 참고
- 같은 날 2차: 열 순서 ID·Month·Date·User·Class…로 변경, A·B 회색+잠금, Account 열 삭제(memo로 이동), 정산 이름을 송금 방향으로 변경, 결제자별 뷰 추가, 웹앱 배포 버전 8. 변경 전 Data는 숨김 탭 `Data_백업_20261203_열이동전`

---

## 진행 이력 (2026-12-07) — 시트 정리·대시보드 개편

- 카드 명세서 검토 탭(카드내역_검토) + S1 반영 버튼(applyCardReview) 추가
- 옛 Analysis·01~04·Sheet8·reference·convert_needed·web-link 탭 삭제, 대시보드를 새로 만들고 추이·브릿지·정산·점검·설정 탭 추가
- 브릿지: 전월 고정 대신 두 달을 골라 비교 + 월별 추이표. 추이: 카테고리별 월 금액·누적 금액 + 차트
- 글꼴 Noto Sans KR, 남색 헤더, 입력 칸은 연노랑. Data 탭 M열 이후·Entity G열 이후 빈 열 삭제
- 웹앱 분석 탭 버튼 이름 '스프레드시트 데이터 점검'으로 변경, 웹앱 배포 버전 9 (URL 동일)

---

## 진행 이력 (2026-12-07 저녁) — 쿠팡 대조·송도·정산 이름

- 쿠팡 주문(10/1~11/30, 86건)을 카드 승인번호로 Data와 대조: 실제 결제 74건 모두 있음. 10/2 아기 변기 ₩9,999 누락분 추가
- 품목 미입력 66건에 실제 상품명 채움(`쿠팡-상품명`), 카테고리 50건 수정
- 부담자 '송도' 추가, 정산 이름을 공용→밴드 / 밴드→공용처럼 사람별로 변경 (Code.gs·index.html·정산·점검/대시보드 수식), 웹앱 배포 버전 10

---

## 진행 이력 (2026-12-10) — 구매처 분석 탭

- 새 탭 **구매처**(대시보드 L2 기준 월을 따름, 공동 부담만): 구매처별 기준 월 요약 + 스파크라인, 월별 쌓은 막대 차트, 월별 금액·건수 히트맵, 구매처×카테고리 표, 요일별 패턴
- 구매처 탭 맨 아래 상세 내역: 구매처 드롭다운 → 해당 내역 전체를 금액 내림차순으로 (같은 금액은 최근 날짜 먼저)
- 대시보드 아래 '더 보기'에 구매처 탭 추가
- 쇼핑 예산 5만 원 → 월 생활비 예산 80만 원(2월~). 대시보드 카테고리 요약 1~7(생활비) 하늘색 / 8~14 회색, TOP 20 + '생활비만 보기' 체크박스(L44)
- Data A·B열 보호를 '경고만'으로 바꿈 (수정하려면 확인창)

## 진행 이력 (2026-12-10 밤) — 품목 표기 통일·품목 탭

- 쿠팡 품목 표기 통일 65건 (분유 15, 기저귀 10, 이유식 용기 6, 탄산수·실내 슬리퍼·휴지 각 5, 유산균·물티슈 각 4, 젖병세정제 3, 젖병솔·엽산·주방세제 각 2, 분유+기저귀·아토팜 탑투토 워시 각 1). 원래 표기는 '변경 기록' 탭에 남김. 분유포트·기저귀갈이대는 다른 물건이라 제외
- 새 탭 **품목**: 품목별 지출(분유에 얼마 쓰는지 등)
- 추가 통일: 쿠팡이츠 배달/쿠팡이츠 배달 음식→쿠팡이츠, 주식회사 우아한형제들·배달의민족 배달→배민, 메가→메가커피, GS 계열→편의점, 쿠팡 월회비 11건→'쿠팡 멤버십'(5. 기타·구독/멤버십, 7,980 오타→7,890). 쿠팡이츠·배민인데 구매처가 '쿠팡'이던 6건은 '배달'로
- **버그 수정:** Data 이름 범위(D_ID~D_MEMO)가 2~862행으로 고정돼 있어 862행 아래 29줄이 모든 분석에서 빠지고 있었음 → Data 시트 끝(1892행)까지 넓힘. Data 시트 행 수를 늘리면 이름 범위도 같이 늘려야 함 (행을 '중간에 삽입'하면 자동으로 늘어남)
- 품목 이름 규칙: 같은 물건은 같은 이름으로 (브랜드·'쿠팡-'·'나윤' 같은 앞말 없이). 예: 분유, 기저귀, 물티슈, 유산균, 탄산수, 휴지

## 진행 이력 (2026-12-10 밤 2) — 구매처(Store) 칸 추가

- Data G(SubCategory)와 I(Item) 사이에 **H Store(구매처)** 열 추가. 세부 카테고리는 '종류'로: 쿠팡·온라인→온라인 쇼핑, 당근→중고거래
- 기존 889줄 자동 분리: 구매처 766줄 채움 (쿠팡 478, 쿠팡이츠 44, 메가커피 18, 배민 15 …), 123줄은 가게 이름이 없어 빈칸. 예: '쿠팡 주문-라탄 수납장' → 쿠팡 / 라탄 수납장, '메가커피' → 메가커피 / (빈칸). 오늘 '편의점'으로 바꾼 GS 4건은 GS25로 복구. 백업: 숨긴 탭 `Data_백업_20261210_구매처전`
- Apps Script: `COLN`에 STORE:8 (이후 한 칸씩 밀림), `DATA_COLS` 13, `ENT.STORE` 7, 웹 저장(create/update)에 Store, doGet entities.Store, 카드내역_검토 J열 Store(REVIEW_COLS 18, 버튼 T1). 웹앱 버전 12로 재배포
- 카드내역_검토 탭에도 J Store 열 추가 (가맹점 이름은 여기에)
- 웹앱: 입력 폼에 🏪 구매처(자동완성), 목록·필터·분석에 구매처, 분석 탭 '구매처별'·'종류별' 막대
- 구매처 탭은 Store 기준(상위 16곳 자동), 품목 탭 구매처 열도 Store 기준
- 이름 범위 `D_STORE` 추가

## 진행 이력 (2026-12-10 밤 3) — 대시보드 정산 카드

- 대시보드 10~14행에 '정산 대기 (누적)' 카드 4개 추가: 밴드가 받을 돈(공용→밴드 + 초딩→밴드), 초딩이 받을 돈(공용→초딩 + 밴드→초딩), 밴드가 낼 돈(밴드→공용(송도 몫 표시) + 밴드→초딩), 초딩이 낼 돈(초딩→공용 + 초딩→밴드). 아래 줄에 상계 결과(밴드·초딩·공용 통장 순액)
- 행이 6줄 밀려서 TOP 20 '생활비만 보기' 체크박스는 L50, 하단 안내는 B73

## 개발 방법

### GitHub 코드 수정 후 배포

```bash
cd /Users/jeongyong/workspace/home_calculator/family-account-book
# index.html 수정 후
git add index.html
git commit -m "feat: 설명"
git push https://dragonfly37:TOKEN@github.com/dragonfly37/family-account-book.git main
```

GitHub Pages는 push 후 1~2분 내 자동 배포.

### GAS 코드 수정

GAS 편집기에서 수정하거나, Claude Code MCP(`mcp__google-workspace__gas_push`)로 직접 배포 가능:
- 스크립트 ID: `15kCzY8WxbVaaKIJH5B-NULgWYQ6kqDV66kcPma_Wvl2lf2WZnErSL3Ct`
- 배포 후 **웹앱 재배포 필요** (GAS 편집기 → 배포 → 새 배포 또는 기존 배포 업데이트)

> **주의:** GAS 코드 변경은 gas_push로 저장되지만, 웹앱 URL이 동일하게 유지되려면 "기존 배포 업데이트"를 선택해야 함.

### GAS 일회성 함수 실행

`gas_run` MCP가 이 프로젝트에서 막혀 있어 GAS 편집기에서 직접 실행 필요:
1. GAS 편집기 열기
2. 상단 드롭다운에서 함수명 선택
3. ▶ 실행

### 스프레드시트 분석

분석 탭(대시보드·추이·브릿지·구매처·품목·정산·점검)은 수식이라 따로 업데이트할 필요 없음.  
행 번호까지 보는 데이터 점검: 웹 가계부 분석 탭 [스프레드시트 데이터 점검] 버튼, 또는 시트 메뉴 📊 가계부 → 데이터 무결성 검사 (결과는 숨긴 무결성체크 탭).

---

## 계정 정보

| 항목 | 값 |
|---|---|
| GitHub 계정 (가계부 레포) | `dragonfly37` |
| GitHub 계정 (메인) | `JYdragon37` (가계부 레포 협업자) |
| Claude GitHub App | dragonfly37·JYdragon37 양쪽에 설치 → Claude 세션에서 직접 push 가능 |
| Google 계정 (GAS/Sheets) | 개인 계정 (dragonfly37 연동) |
