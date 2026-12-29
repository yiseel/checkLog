# CheckLog (체크로그)

습관 · 할 일 · 일기 · 일정과 월 목표 · 가계부를 하루 단위로 기록하는 개인용 데일리 플래너입니다.
홈 화면에 설치해서 앱처럼 쓰는 PWA이고, 로그인하면 기록이 계정별로 Supabase에 저장됩니다.

## 기술 구성

| 구분 | 사용 |
| --- | --- |
| 화면 | 바닐라 JavaScript (프레임워크 없음) · `index.html` + `app.js` + `style.css` |
| 빌드 | Vite 6 |
| 앱 설치 · 오프라인 | `vite-plugin-pwa` (서비스 워커 자동 갱신, Workbox 캐시) |
| 로그인 · 저장 | Supabase (Auth + `planner_state` 테이블) |
| 음력 | `korean-lunar-calendar` (한국천문연구원 기준, 1000~2050년) |
| 배포 | Vercel (`vercel.json`) |
| 글꼴 | Google Fonts (Chiron GoRound TC, Nanum Gothic, Chango) |

## 파일 구조

```
할일앱/
├─ index.html              # 뼈대: header(제목·로그인 버튼·주간 달력 자리) + <main id="view">
├─ app.js                  # 앱 전체 로직 (저장·로그인·화면 렌더링·라우팅·이벤트 처리)
├─ style.css               # 전체 스타일
├─ vite.config.js          # Vite + PWA 설정 (매니페스트, 캐시 규칙)
├─ vercel.json             # SPA 라우팅 rewrite, sw.js · manifest 캐시 헤더
├─ supabase/schema.sql     # DB 스키마 · RLS 정책 · 트리거 (여러 번 실행해도 안전)
├─ scripts/make-pwa-icons.mjs  # favicon.svg와 같은 그림의 PNG 아이콘 생성
└─ public/                 # 파비콘 · PWA 아이콘
```

## 실행 방법

```bash
npm install
npm run dev       # 개발 서버
npm run build     # dist/ 에 빌드
npm run preview   # 빌드 결과 미리보기
```

### 환경 변수 (`.env`, git에 올리지 않음)

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
```

두 값이 없으면 Supabase 없이 동작합니다. 이때는 이 기기의 `localStorage`에만 저장됩니다.

### Supabase 준비

1. SQL Editor에서 `supabase/schema.sql`을 실행합니다.
2. Authentication > Sign In / Providers > Email 에서 **Confirm email을 끕니다.**
   앱은 아이디를 `아이디@checklog.local` 형태의 내부용 이메일로 바꿔 가입시키기 때문에 실제 메일을 보내지 않습니다.

### 아이콘 다시 만들기

```bash
node scripts/make-pwa-icons.mjs
```

## 화면과 기능

화면은 해시 주소(`#/...`)로 나뉩니다.

| 주소 | 화면 |
| --- | --- |
| `#/` | 메인: 주간 달력 + 습관 · 할 일 · 일기 |
| `#/routines` | 습관 관리 (목록, 순서 변경) |
| `#/routine/new` · `#/routine/edit/:id` | 습관 추가 · 수정 팝업 |
| `#/events` | 일정 관리 (달력 + 목록) |
| `#/event/new` · `#/event/edit/:id` | 일정 추가 · 수정 팝업 |
| `#/stats` | 월간 현황 |
| `#/stats/year` | 연간 현황 |
| `#/money` | 월 고정지출 (그 달 수입 · 고정지출) |
| `#/money/expense/:id` | 고정지출 하나의 세부 내역 |
| `#/login` | 로그인 · 회원가입 |

습관 · 일정 · 가계부 관리 화면은 로그인해야 들어갈 수 있습니다.

### 메인 (`#/`)

- **달력**: header 안에 오늘부터 7일이 나오고, 펼치면 한 달 전체를 볼 수 있습니다. 기록이 있는 날에는 점이 찍힙니다. 날짜를 누르면 그날 기록으로 바뀝니다.
- **월 목표**: 일정 위에 있고, 선택한 날짜가 속한 달의 목표 · 다짐만 나옵니다. 할 일처럼 + 버튼으로 편집 모드를 켜서 추가 · 수정 · 삭제합니다. 체크박스 없이 글머리 점과 문장만 보여줍니다. 입력 줄 아래 색상 칸(기본 하늘색 + 파스텔 8색)으로 목표마다 점 색을 고를 수 있고, 연달아 입력하면 직전에 고른 색을 이어 씁니다.
- **습관**: 그날 해야 하는 습관만 나옵니다. 체크박스로 완료를 표시하고, 이름을 눌러도 다른 동작은 하지 않습니다. 추가 · 수정은 › 버튼으로 들어가는 습관 관리 화면에서 합니다.
- **할 일**: + 버튼으로 편집 모드를 켜면 추가 · 수정 · 삭제 · **내일로 미루기**를 할 수 있습니다. 미루기는 아직 완료하지 않은 할 일에만 나오고, 누르면 다음 날 목록 맨 아래로 옮겨집니다.
- **일기**: 하루 한 편. 기분 이모지(😄 신남 · 😊 좋음 · 🙂 평온 · 😐 그저 그럼 · 😔 우울 · 😢 슬픔 · 😠 화남 · 😴 피곤)를 함께 고를 수 있습니다.

- **월 고정지출**: 맨 아래에 제목과 › 버튼만 있고, 누르면 가계부 화면으로 들어갑니다.

### 가계부 (`#/money`)

- 달을 넘겨 가며 봅니다. 맨 위에 그 달의 수입(첫 줄)과 고정지출 합계 · 남은 돈(둘째 줄)이 나옵니다.
- 합계 아래 **수입(월급)** 줄을 누르면 그 달 수입을 입력합니다. 입력한 금액은 다음 달에도 그대로 이어지고, 금액이 바뀐 달에만 다시 입력하면 그 달부터 새 금액이 됩니다. 비우면 그 달부터 수입 없음.
- **고정지출**: + 버튼으로 카테고리 · 내역명 · 매달 금액 · 메모를 입력하면, **등록한 달부터 매달 자동으로** 나옵니다. 줄 왼쪽 띠와 카테고리 표시가 카테고리 색으로 나옵니다.
  - 고치면 **보고 있는 달부터** 적용되고 지난 달은 그대로 남습니다(달별 버전으로 저장).
  - 삭제는 등록한 달에서 하면 완전히 지워지고, 그 뒤 달에서 하면 **그 달부터 그만두기**가 됩니다.
- 고정지출 한 줄을 누르면 **세부 내역**(`#/money/expense/:id`)으로 들어가 금액을 나눠 적습니다(예: ETF 50만원 → S&P500 20만원 · … ). 하단에 세부 합계, 매달 금액, 나누지 않은 금액(또는 초과)이 나옵니다.
- 금액을 비워 두면 세부 내역 합계가 그 고정지출의 금액이 됩니다.
- **저축**: 카테고리가 저축(또는 이름에 저축 · 적금 · 예금이 들어간 카테고리)이면 **시작일**(직접 입력 — 2026.09.15 · 2026-9-15 · 20260915 등 — 또는 달력 아이콘으로 선택)과 **기간(년 · 개월)**을 넣을 수 있습니다. 시작일만 넣어도 저장되고, 시작한 달부터 보고 있는 달까지 몇 회차인지와 지금까지 납입액을 계산해 목록(`22회차`)과 세부 내역의 "저축 현황" 카드에 보여주며, 세부 내역 화면의 기간 문구가 "2026.9.15부터 매달"처럼 시작일 기준으로 바뀝니다.
  - 입력하는 동안 만기일 · 총 납입 횟수 · 만기까지 납입액을 미리 보여줍니다.
  - 목록 줄에 `만기 2029.3.15 · 10/36회`가 나오고, 세부 내역 화면에 D-day, 납입 진행 막대, 시작일 · 만기일, 보고 있는 달까지 납입한 금액, 만기까지 총 납입액이 나옵니다.
  - 만기일은 시작일 + 기간(1/31 + 1개월 → 2/28처럼 말일로 맞춤)이고, 마지막 납입 달 다음부터는 목록에 나오지 않습니다(직접 그만두기를 한 경우는 그 설정을 따름).
  - 이자는 계산하지 않고 납입 원금만 셉니다.
- **카테고리별**: 비율 막대와 카테고리별 합계. 연필 버튼(또는 고정지출 팝업의 "카테고리 관리")으로 카테고리를 추가 · 수정 · 삭제합니다. 기본 카테고리는 식비 · 생활 · 교통 · 주거·통신 · 쇼핑·여가 · 의료·건강 · 저축 · 투자 · 기타이고, 색은 파스텔 12색 중에서 고릅니다. 삭제한 카테고리의 고정지출은 "미분류"가 됩니다.

### 습관

- 이모지, 이름, 색(파스텔 8색), 메모, 시작일을 둘 수 있습니다.
- 빈도는 세 가지입니다.
  - **매일**
  - **요일 지정**: 고른 요일에만 나옵니다.
  - **주 N회**: 매일 나오고, 월요일 시작 기준으로 이번 주 몇 번 했는지 보여줍니다.
- 관리 화면에서 끌어서 순서를 바꿀 수 있습니다.

### 일정

- 제목, 시작 · 종료 날짜와 시간, 하루 종일, 장소, 색, 메모를 둘 수 있습니다.
- 반복: 안 함 · 매일 · 매주 · 매월 · 매년
- **음력 일정**: 날짜를 음력 달력으로 고를 수 있고, 매월 · 매년 반복을 음력 날짜 기준으로 계산합니다(예: 음력 생일). 저장은 항상 양력으로 합니다.

### 월간 현황 (`#/stats`)

달을 골라서 보고, 탭이 네 개 있습니다.

- **종합**: 월간 달력에 날짜별 기록을 모아 보여주고, 달력 아래에 그 달의 월 목표가 나옵니다.
- **습관**: 습관별 그 달 달성률
- **할 일**: 그 달 전체 완료율과, 주차별 카드(일요일 시작) 안에 날짜(`3일 (월)`)별 할 일 목록 · 완료율. 할 일이 없는 주는 카드를 만들지 않습니다.
- **일기**: 기분 요약과 주차별 일기 카드. 일기를 쓴 줄을 누르면 일기장 모양 팝업으로 전체 내용을 봅니다.

아직 오지 않은 달은 안내 문구를 함께 보여줍니다.

### 연간 현황 (`#/stats/year`)

월간 현황 종합 탭의 달력 아래 **연간 현황 보기** 버튼으로 들어갑니다.

- 해를 골라서 보고, 맨 위에 그 해 합계(습관 달성률 · 할 일 달성률 · 작성한 일기)가 나옵니다.
- 아래에 1월~12월이 한 줄씩 나오고, 달마다 종합 탭과 같은 세 값을 보여줍니다. 월 목표가 있는 달은 그 아래에 목표가 함께 나옵니다.
- 한 줄을 누르면 그 달의 월간 현황으로 갑니다.
- 아직 오지 않은 달과 처음 기록하기 전 달은 흐리게 표시하고, 습관 달성률은 `-`로 둡니다.

## 데이터

### 앱 안의 데이터 구조

`app.js`의 `emptyDB()`가 기준입니다.

```js
{
  routines: [],      // [{ id, emoji, name, color, freq: { type: 'daily'|'days'|'weekly', days, times }, memo, startDate }]
  routineChecks: {}, // { 'YYYY-MM-DD': [routineId, ...] }
  todos: {},         // { 'YYYY-MM-DD': [{ id, text, done }] }
  diary: {},         // { 'YYYY-MM-DD': '내용' | { text, mood } }   ← 기분이 있을 때만 객체
  events: [],        // [{ id, title, start, end, startTime, endTime, place, repeat, lunar, color, memo }]
  goals: {},         // { 'YYYY-MM': [{ id, text, color? }] }   ← 월 목표
  money: {           // 가계부
    categories: [],  //   [{ id, name, color }]
    months: {},      //   { 'YYYY-MM': { income } } ← 금액이 바뀐 달에만 저장, 다음 입력 전까지 이어짐
    fixed: [],       //   [{ id, startMonth, endMonth, autoEnd, saving: { start, years, months },
                     //      versions: [{ from, categoryId, name, amount, memo, items: [{ id, name, amount }] }] }]
  },
}
```

- 일기는 예전 데이터와 맞추려고 두 가지 모양으로 저장됩니다. 읽을 때는 꼭 `diaryText()` · `diaryMood()` · `hasDiary()`를 씁니다.
- 예전 진한 색으로 저장된 습관은 `routineColor()`가 같은 자리의 파스텔 색으로 바꿔 보여줍니다.

### 저장 흐름

1. 바뀔 때마다 `saveDB()`가 `localStorage`(`daily-planner-v1`)에 바로 저장하고 수정 시각을 남깁니다.
2. 로그인 상태면 0.35초 뒤 `pushDB()`가 Supabase `planner_state`에 계정당 한 줄로 upsert 합니다.
3. 로그인하면 `hydrateFromSupabase()`가 서버 데이터를 불러옵니다.
   - 같은 계정이고 이 기기 데이터가 더 최근이면 → 이 기기 데이터를 서버에 올립니다.
   - 그 밖에는 → 서버 데이터로 바꿉니다.
   - 서버에 데이터가 없으면 → 로그인 기능 이전의 공용 데이터(`id = 'default'`)가 있을 때 `claim_default_planner()`로 이 계정 것으로 가져옵니다.
4. 로그인하지 않으면 습관 체크 · 할 일 · 일기 쓰기 같은 저장 동작(`WRITE_ACTIONS`)을 누를 때 로그인을 안내합니다.

### Supabase 테이블

| 테이블 | 내용 |
| --- | --- |
| `profiles` | 계정 아이디(`username`). 가입하면 트리거 `handle_new_user`가 자동으로 만듭니다. |
| `planner_state` | 계정별 전체 기록(`routines` · `routine_checks` · `todos` · `diary` · `events` · `goals` · `money`, 모두 jsonb). RLS로 본인 줄만 읽고 씁니다. |

`events` · `goals` · `money` 컬럼이 없는 예전 DB에서는 그 항목(일정 · 월 목표 · 가계부)만 이 기기에 남기고 나머지는 저장합니다. 이 경우 `schema.sql`을 다시 실행하면 됩니다.

### 로그인 규칙

- 아이디: 영문 소문자 · 숫자 · 밑줄 4~20자
- 비밀번호: 6자 이상
- `@`가 들어간 값을 넣으면 이메일 계정으로 보고 그대로 로그인합니다.

## app.js 구성

파일 하나에 기능별 단락으로 나뉘어 있습니다. 위에서부터 순서대로:

| 단락 | 주요 함수 |
| --- | --- |
| 저장소 · 동기화 | `loadDB`, `saveDB`, `pushDB`, `hydrateFromSupabase` |
| 로그인 | `signIn`, `signUp`, `handleSession` |
| 날짜 유틸 | `fmt`, `parse`, `addDays`, `mondayOf` |
| 화면 상태 | `ui` (선택 날짜, 편집 모드 등) |
| 습관 · 일기 도메인 | `routineAppliesTo`, `weeklyCount`, `diaryText`, `setDiary` |
| 메인 렌더링 | `renderCalendar`, `renderGoals`, `renderRoutines`, `renderTodos`, `renderDiary`, `renderMain` |
| 습관 관리 | `openRoutineForm`, `renderRoutineForm`, `renderRoutineSortList` |
| 일정 · 음력 | `toLunar`, `fromLunar`, `eventsOn`, `openEventForm`, `renderEventPage` |
| 가계부 | `moneyData`, `renderMoneyMain`, `renderMoneyPage`, `renderExpenseDetail`, `renderMoneyModal` |
| 월간 현황 | `renderStats`, `renderMonthCalendar`, `renderGoalSummary`, `renderMonthTodos`, `renderMonthDiary`, `showDiaryPopup` |
| 공용 UI | `showDialog`(alert/confirm 대체), `showToast` |
| 로그인 화면 · 라우팅 | `renderLogin`, `route` |
| 이벤트 처리 | `onViewClick` — 버튼의 `data-action` 값으로 동작을 나눕니다 |

새 버튼을 만들 때는 `data-action="이름"`을 달고 `onViewClick`의 `switch`에 `case`를 추가합니다. 저장이 일어나는 동작이면 `WRITE_ACTIONS`에도 넣습니다.

## 배포

- Vercel에 올리고, 환경 변수 두 개(`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`)를 프로젝트 설정에 넣습니다.
- `vercel.json`이 정적 파일을 뺀 모든 주소를 `index.html`로 돌리고, `sw.js` · `manifest.webmanifest`는 캐시하지 않게 합니다. 새 버전을 배포하면 서비스 워커가 자동으로 갱신됩니다.
