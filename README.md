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
