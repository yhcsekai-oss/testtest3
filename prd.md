# PRD: 회의 액션 아이템 트래커 (Meeting Action Item Tracker)

**버전:** 1.0.0  
**작성일:** 2026-05-13  
**파일:** `todo.html` (단일 HTML 파일, 빌드 불필요)

---

## 1. 개요 (Overview)

회의에서 발생한 액션 아이템을 팀원별로 추적하고 진행 상황을 한눈에 파악할 수 있는 경량 웹 앱. 단일 HTML 파일로 구성되어 별도 서버·빌드 없이 더블클릭만으로 실행 가능하다.

---

## 2. 기술 스택

| 항목 | 내용 |
|------|------|
| 구조 | 단일 `.html` 파일 (HTML + CSS + JS 인라인) |
| 스타일링 | Tailwind CSS v3 (CDN) — `darkMode: 'class'` 설정 |
| 스크립팅 | Vanilla JavaScript (ES6+), 외부 라이브러리 없음 |
| 데이터 저장 | 인메모리 JavaScript 배열 (페이지 새로고침 시 초기화) |
| 실행 환경 | 모든 최신 브라우저 (Chrome, Safari, Firefox, Edge) |

---

## 3. 레이아웃 구조

```
┌──────────────────────────────────────────────┐
│ 제목 + 부제목          [🌐 언어] [🌙 테마]   │  ← 헤더
├──────────────────────────────────────────────┤
│ [항목 입력──────────] [담당자] [마감일] [추가] │  ← 입력 폼
├──────────────────────────────────────────────┤
│ 전체 N개  완료 N개  미완료 N개                │  ← 통계 바
├──────────────────────────────────────────────┤
│ ☐ 완료 │ 항목       │ 담당자 │ 마감일 │ 삭제 │  ← 테이블 헤더
│ ☐      │ 항목명     │ 홍길동 │ 날짜   │  ✕  │
│ ☑      │ ~~완료항목~~│ 김철수 │ 날짜   │  ✕  │
│ (빈 상태 메시지)                              │
└──────────────────────────────────────────────┘
```

- 최대 너비: `max-w-4xl` (896px), 가운데 정렬
- 전체 배경: 라이트 `bg-gray-50` / 다크 `bg-gray-900`
- 패딩: `p-8`

---

## 4. 데이터 모델

각 액션 아이템은 아래 구조의 JavaScript 객체로 관리한다.

```js
{
  id:    Number,   // 자동 증가 정수 (nextId++)
  task:  String,   // 항목명 (필수)
  owner: String,   // 담당자 이름 (미입력 시 "미지정" / "Unassigned")
  due:   String,   // 마감일 (ISO 8601: "YYYY-MM-DD", 미입력 시 빈 문자열)
  done:  Boolean   // 완료 여부 (기본값: false)
}
```

### 시드 데이터 (초기값 5개)

```js
let items = [
  { id: 1, task: "벤치마크 표 업데이트",        owner: "김민준", due: "2026-01-20", done: false },
  { id: 2, task: "고객 미팅 결과 정리 및 공유", owner: "이서연", due: "2026-01-17", done: true  },
  { id: 3, task: "VARCO Voice 데모 시나리오 작성", owner: "박지호", due: "2026-01-24", done: false },
  { id: 4, task: "평가 데이터셋 라이선스 검토",  owner: "최유진", due: "2026-01-22", done: false },
  { id: 5, task: "Q1 로드맵 슬라이드 최종 확인", owner: "정하윤", due: "2026-01-31", done: true  },
];
let nextId = 6;
```

---

## 5. 기능 명세

### 5-1. 항목 추가

| 항목 | 명세 |
|------|------|
| 트리거 | **추가 버튼** 클릭 또는 항목 입력란에서 **Enter** 키 |
| 필수 필드 | `항목(task)` — 비어 있으면 포커스 이동 후 추가 중단 |
| 선택 필드 | `담당자(owner)`, `마감일(due)` |
| 담당자 기본값 | 미입력 시 현재 언어에 맞게 `"미지정"` (ko) / `"Unassigned"` (en) |
| 추가 후 동작 | 세 입력 필드 모두 초기화, 목록 즉시 리렌더링 |

```js
function addItem() {
  const task  = document.getElementById("inp-task").value.trim();
  const owner = document.getElementById("inp-owner").value.trim();
  const due   = document.getElementById("inp-due").value;
  if (!task) { document.getElementById("inp-task").focus(); return; }
  items.push({ id: nextId++, task, owner: owner || i18n[lang].unassigned, due, done: false });
  // 입력 초기화 후 render()
}
```

### 5-2. 완료 토글

| 항목 | 명세 |
|------|------|
| 트리거 | 행의 체크박스(`<input type="checkbox">`) 변경 이벤트 |
| 동작 | 해당 `id`의 `done` 값을 `!done`으로 반전 후 리렌더링 |
| 완료 상태 시각 효과 | 텍스트에 취소선(`line-through`) + 회색 처리 + 행 배경 변경 |
| 마감 초과 면제 | `done: true`인 항목은 마감일 초과 경고 표시 안 함 |

### 5-3. 항목 삭제

| 항목 | 명세 |
|------|------|
| 트리거 | 각 행 우측의 `✕` 버튼 클릭 |
| 동작 | `items` 배열에서 해당 `id` 필터 제거 후 리렌더링 |
| 확인 다이얼로그 | 없음 (즉시 삭제) |

### 5-4. 마감일 초과 감지

| 항목 | 명세 |
|------|------|
| 조건 | `due` 있음 AND `done: false` AND `new Date(due) < 오늘 날짜` |
| 시각 효과 | 마감일 텍스트를 빨간색(`text-red-400`)으로, `⚠` 아이콘 추가 |
| 날짜 비교 기준 | `new Date(new Date().toDateString())` — 시간 제거 후 날짜만 비교 |

```js
function isOverdue(due, done) {
  if (!due || done) return false;
  return new Date(due) < new Date(new Date().toDateString());
}
```

### 5-5. 진행 상황 요약 (통계 바)

- **전체**: `items.length`
- **완료**: `items.filter(i => i.done).length`
- **미완료**: 전체 − 완료
- 리렌더링 시마다 자동 갱신
- 숫자는 bold 처리 + 색상 구분 (전체: 기본, 완료: 초록, 미완료: 주황)

### 5-6. 빈 상태 메시지

- `items.length === 0`일 때 테이블 하단에 중앙 정렬 메시지 표시
- `hidden` 클래스 토글 방식 (`classList.toggle("hidden", items.length > 0)`)

---

## 6. 다크 모드

### 동작 방식

- Tailwind `darkMode: 'class'` 전략 사용
- `<html>` 요소에 `dark` 클래스 토글로 전환
- CSS 변수 `--cal-filter`를 통해 날짜 입력 캘린더 아이콘도 다크 처리

```js
function toggleTheme() {
  dark = !dark;
  document.documentElement.classList.toggle("dark", dark);
  document.documentElement.style.setProperty("--cal-filter", dark ? "invert(1)" : "none");
}
```

```css
input[type="date"]::-webkit-calendar-picker-indicator {
  filter: var(--cal-filter, none);
}
```

### 색상 토큰 대응표

| 요소 | 라이트 | 다크 |
|------|--------|------|
| 페이지 배경 | `bg-gray-50` | `bg-gray-900` |
| 카드/폼 배경 | `bg-white` | `bg-gray-800` |
| 테이블 헤더 배경 | `bg-gray-100` | `bg-gray-700` |
| 입력 필드 배경 | `bg-white` | `bg-gray-700` |
| 행 구분선 | `border-gray-100` | `border-gray-700` |
| 완료된 행 배경 | `bg-gray-50` | `bg-gray-700/40` |
| 호버 배경 | `hover:bg-blue-50/30` | `hover:bg-blue-900/20` |
| 항목 텍스트 | `text-gray-800` | `text-gray-100` |
| 완료 항목 텍스트 | `line-through text-gray-400` | `line-through text-gray-500` |
| 담당자 텍스트 | `text-gray-600` | `text-gray-400` |
| 삭제 버튼 | `text-gray-300 hover:text-red-400` | `text-gray-600 hover:text-red-400` |
| 토글 버튼 아이콘 | `🌙` | `☀️` |

---

## 7. 다국어 지원 (i18n)

### 구조

`i18n` 객체에 `ko` / `en` 두 개의 언어 딕셔너리를 선언하고, `lang` 변수로 현재 언어를 관리한다.

```js
const i18n = {
  ko: { title, subtitle, darkMode, lightMode, langSwitch,
        lblTask, lblOwner, lblDue, phTask, phOwner, btnAdd,
        statTotal(n), statDone(n), statPending(n),
        thDone, thTask, thOwner, thDue, thDel,
        empty, unassigned },
  en: { /* 동일 구조 */ }
};
let lang = "ko"; // 초기 언어
```

### 번역 항목 전체 목록

| Key | 한국어 | 영어 |
|-----|--------|------|
| `title` | 회의 액션 아이템 트래커 | Meeting Action Item Tracker |
| `subtitle` | VARCO Voice Q1 미팅 | VARCO Voice Q1 Meeting |
| `darkMode` | 다크 모드 | Dark Mode |
| `lightMode` | 라이트 모드 | Light Mode |
| `langSwitch` | English | 한국어 |
| `lblTask` | 항목 | Task |
| `lblOwner` | 담당자 | Assignee |
| `lblDue` | 마감일 | Due Date |
| `phTask` | 액션 아이템 입력 | Enter action item |
| `phOwner` | 이름 | Name |
| `btnAdd` | 추가 | Add |
| `thDone` | 완료 | Done |
| `thTask` | 항목 | Task |
| `thOwner` | 담당자 | Assignee |
| `thDue` | 마감일 | Due Date |
| `thDel` | 삭제 | Delete |
| `empty` | 항목이 없습니다. 위에서 추가해보세요! | No items yet. Add one above! |
| `unassigned` | 미지정 | Unassigned |
| `statTotal(n)` | 전체 **N**개 | Total **N** |
| `statDone(n)` | 완료 **N**개 | Done **N** |
| `statPending(n)` | 미완료 **N**개 | Pending **N** |

### 날짜 형식 (언어별)

| 언어 | 포맷 | 예시 |
|------|------|------|
| 한국어 (`ko`) | `YYYY.MM.DD` | `2026.01.20` |
| 영어 (`en`) | `MM/DD/YYYY` | `01/20/2026` |

### `applyLang()` 적용 대상 DOM ID 목록

| DOM ID | 변경 속성 |
|--------|-----------|
| `ui-title` | `textContent` |
| `ui-subtitle` | `textContent` |
| `lang-label` | `textContent` |
| `theme-label` | `textContent` |
| `lbl-task` | `textContent` |
| `lbl-owner` | `textContent` |
| `lbl-due` | `textContent` |
| `inp-task` | `placeholder` |
| `inp-owner` | `placeholder` |
| `btn-add` | `textContent` |
| `th-done` | `textContent` |
| `th-task` | `textContent` |
| `th-owner` | `textContent` |
| `th-due` | `textContent` |
| `th-del` | `textContent` |
| `empty-msg` | `textContent` |

---

## 8. UI 컴포넌트 상세

### 헤더 버튼 공통 스타일

```
flex items-center gap-2 px-3 py-2 rounded-lg border
border-gray-200 dark:border-gray-700
bg-white dark:bg-gray-800
text-sm text-gray-600 dark:text-gray-300
hover:bg-gray-100 dark:hover:bg-gray-700
transition-colors
```

### 입력 폼 레이아웃

| 필드 | 너비 | 비고 |
|------|------|------|
| 항목 입력 | `flex-1` (나머지 공간 전부) | `min-w-0` 포함 |
| 담당자 | `w-32` (128px) | `shrink-0` |
| 마감일 | `w-36` (144px) | `shrink-0`, `type="date"` |
| 추가 버튼 | 내용 기준 (auto) | `shrink-0`, `whitespace-nowrap`, `px-5` |

### 추가 버튼 스타일

```
bg-blue-600 hover:bg-blue-700 text-white
font-semibold rounded-lg px-5 py-2 text-sm
transition whitespace-nowrap
```

### 테이블 컬럼 너비

| 컬럼 | 너비 | 정렬 |
|------|------|------|
| 완료 (체크박스) | `w-8` | 좌측 |
| 항목 | 나머지 | 좌측 |
| 담당자 | `w-32` | 좌측 |
| 마감일 | `w-32` | 좌측 |
| 삭제 | `w-16` | 중앙 |

---

## 9. 함수 목록

| 함수 | 역할 |
|------|------|
| `applyLang()` | 현재 `lang`에 맞게 모든 DOM 텍스트 업데이트 |
| `toggleLang()` | `lang` ko↔en 토글 후 `applyLang()` + `render()` 호출 |
| `toggleTheme()` | `dark` 토글, `<html>` 클래스 변경, 캘린더 필터 적용 |
| `formatDate(str)` | `"YYYY-MM-DD"` → 언어별 형식 문자열 반환 |
| `isOverdue(due, done)` | 마감일 초과 여부 boolean 반환 |
| `render()` | `items` 배열 기반으로 tbody + 통계 전체 리렌더링 |
| `addItem()` | 입력값 검증 후 `items`에 push, 필드 초기화, `render()` |
| `toggleDone(id)` | 해당 id의 `done` 반전 후 `render()` |
| `deleteItem(id)` | 해당 id 제거 후 `render()` |
| `escapeHtml(str)` | `&`, `<`, `>` XSS 이스케이프 처리 |

---

## 10. 초기화 순서

페이지 로드 시 `<script>` 블록 끝에서 다음 순서로 실행:

```js
applyLang();  // 1. 언어 적용 (기본: "ko")
render();     // 2. 초기 데이터 렌더링
```

---

## 11. 보안 처리

- 모든 사용자 입력 텍스트는 `escapeHtml()`을 통해 `innerHTML` 삽입 전 이스케이프 처리
- XSS 방어 대상: `task`, `owner` 필드

```js
function escapeHtml(str) {
  return str
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
}
```

---

## 12. 확장 고려사항 (미구현)

| 기능 | 설명 |
|------|------|
| 로컬스토리지 저장 | `localStorage`에 `items` 직렬화 저장 → 새로고침 후에도 유지 |
| 항목 수정(인라인 편집) | 행 클릭 시 편집 모드 진입 |
| 정렬/필터 | 마감일 순, 완료 여부, 담당자별 필터 |
| 다중 언어 추가 | `i18n` 객체에 키 추가만으로 확장 가능 |
| 우선순위 필드 | `priority: "high" | "medium" | "low"` 컬럼 추가 |
| CSV 내보내기 | `items` 배열 → CSV Blob 다운로드 |
| 드래그 앤 드롭 정렬 | HTML5 Drag API 또는 SortableJS 연동 |
