# 나를 소개하는 웹페이지

외부 라이브러리 없이 HTML, CSS, JavaScript만으로 만든 반응형 포트폴리오입니다.

- 배포 URL: https://leeyguk-sys.github.io/portfolio/
- 저장소: https://github.com/leeyguk-sys/portfolio

## 사용 기술

- HTML5 (시맨틱 태그)
- CSS3 (CSS 변수, Flexbox, Grid, 미디어 쿼리)
- JavaScript ES6+ (fetch, async/await, Intersection Observer, localStorage)
- GitHub REST API, GitHub Pages, Google Fonts

## 주요 기능

- 모바일 퍼스트 반응형 레이아웃 (768px, 1024px)
- 다크 모드: 로컬스토리지에 저장, 첫 방문 시 시스템 설정 감지
- 햄버거 메뉴, 부드러운 스크롤, 위로 버튼, 스크롤 애니메이션, 타이핑 효과
- GitHub 저장소 목록: 로딩 / 성공 / 에러 / 빈 상태, 언어별 필터
- 문의 폼 검증 (필수값, 이메일 형식). 실제 전송 기능은 없음

## 기준값

| 항목 | 값 |
|---|---|
| 헤더 배경 변경 | 스크롤 60px 이상 |
| 위로 버튼 표시 | 스크롤 300px 이상 |
| Intersection Observer threshold | 0.2 |

## 상태 → 렌더링 흐름

| 이벤트 | 상태 | 화면 |
|---|---|---|
| 테마 버튼 클릭 | `state.theme` | `renderTheme()` 전체 색 변경 |
| 페이지 열기, 다시 시도 클릭 | `state.projects.status` | `renderProjects()` 로딩/성공/에러/빈 상태 |
| 필터 버튼 클릭 | `state.projects.filter` | `renderProjects()` 카드 목록 변경 |
| 폼 입력, 제출 | `state.form.errors` | `renderForm()` 에러 표시/숨김 |
| 햄버거 클릭 | `state.menuOpen` | `renderMenu()` 메뉴 표시/숨김 |

## 설계 이유

### 시맨틱 태그 선택 기준

`div`는 의미가 없지만 시맨틱 태그는 역할을 알려 줍니다. 그래서 화면 낭독기와 검색 엔진이 구조를 이해하기 쉽고, 코드를 읽기도 쉽습니다.

| 태그 | 사용한 곳 | 선택 이유 |
|---|---|---|
| `header` | 상단 영역 | 로고와 메뉴가 있는 페이지의 머리 부분 |
| `nav` | 주 메뉴 | 각 섹션으로 이동하는 링크 묶음 |
| `main` | 본문 전체 | 페이지의 핵심 내용, 한 번만 사용 |
| `section` | Hero, About, Skills, Projects, Contact | 제목이 있는 주제 단위 |
| `article` | 프로젝트 카드, 기술 묶음 | 따로 떼어 놓아도 이해되는 단위 |
| `footer` | 하단 영역 | 저작권과 소셜 링크 |

의미 없이 배치만 필요한 곳에는 `div`를 썼습니다.

### addEventListener를 사용한 이유

- **역할 분리:** HTML은 구조, JavaScript는 동작만 맡습니다. 동작을 고칠 때 `main.js`만 보면 됩니다.
- **여러 동작 연결:** `onclick` 속성에는 처리 코드를 하나만 둘 수 있지만, `addEventListener`는 한 요소에 여러 개를 등록할 수 있습니다.
- **이벤트 위임:** 필터 버튼과 다시 시도 버튼은 API 응답 뒤에 만들어집니다. 항상 있는 부모 요소에 이벤트를 한 번만 등록해 처리했습니다.

### 모바일 퍼스트로 작성한 이유

- **점진적 확장:** 좁은 화면의 한 줄 배치를 기본으로 두고, `min-width: 768px`과 `1024px`에서 열을 늘렸습니다.
- **단순한 CSS:** 데스크톱 스타일을 모바일에서 다시 취소하는 코드가 줄어듭니다.
- **성능:** 모바일에서는 기본 규칙 위주로 적용되어 덮어쓰는 스타일이 적습니다.
- **내용 우선:** 좁은 화면부터 설계해 꼭 필요한 내용의 순서를 먼저 정했습니다.

### Flexbox와 Grid 선택 이유

- **네비게이션은 Flexbox:** 로고와 메뉴를 가로 한 방향으로 배치합니다.
- **프로젝트 카드는 Grid:** 행과 열을 함께 다루고, `auto-fit`과 `minmax`로 화면 폭에 맞게 열 수를 바꿉니다.

### 상태를 한 객체에 모은 이유

테마, 메뉴, 프로젝트, 폼의 상태를 `state` 객체에 모았습니다. 이벤트가 상태를 바꾸고 `render` 함수가 그 값으로 화면을 그리므로, 화면이 왜 바뀌었는지 추적하기 쉽습니다.

테마는 로컬스토리지에 저장된 값을 먼저 쓰고, 없으면 시스템 설정을 따릅니다.

### 프로젝트 목록 상태

| 상태 | 나타나는 조건 |
|---|---|
| 로딩 | API 응답을 기다리는 동안 |
| 성공 | 응답이 정상이고 표시할 저장소가 있을 때 |
| 에러 | 403, 404 같은 오류 응답이나 인터넷 연결 실패 |
| 빈 상태 | 응답은 정상이지만 표시할 저장소가 0개일 때 |

### 폼 에러 메시지

| 상황 | 메시지 |
|---|---|
| 이름이 비어 있음 | 이름을 입력하세요. |
| 이메일이 비어 있음 | 이메일을 입력하세요. |
| 이메일 형식이 틀림 | 이메일 형식이 올바르지 않습니다. 예: name@example.com |
| 메시지가 비어 있음 | 메시지를 입력하세요. |

## 폴더 구조

```
portfolio/
├── index.html
├── css/style.css
├── js/main.js
├── images/
└── README.md
```

## 실행 방법

VS Code에서 폴더를 열고 `index.html`을 우클릭한 뒤 **Open with Live Server**를 선택합니다.

## 스크린샷

### 데스크톱
![데스크톱 화면](images/screenshot-desktop.png)

### 모바일
![모바일 화면](images/screenshot-mobile.png)

### 다크 모드
![다크 모드 화면](images/screenshot-dark.png)
