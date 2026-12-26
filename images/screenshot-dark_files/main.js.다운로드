// ========== 0. 설정값 ==========
const GITHUB_USERNAME = 'leeyguk-sys'; // TODO: 내 GitHub 아이디로 바꾸기

const NAV_CHANGE_Y = 60;       // 이만큼 스크롤하면 헤더 배경 변경 (px)
const SCROLL_TOP_Y = 300;      // 이만큼 스크롤하면 '위로' 버튼 표시 (px)
const REVEAL_THRESHOLD = 0.2;  // 요소가 20% 보이면 애니메이션 시작
const TYPING_SPEED = 60;       // 한 글자당 시간 (ms)

// ========== 1. 상태: 화면은 항상 이 값을 보고 그린다 ==========
const state = {
  theme: 'light',
  menuOpen: false,
  projects: { status: 'loading', repos: [], filter: '전체', errorDetail: '' },
  form: { errors: {}, submitted: false },
};

// ========== 2. DOM 선택 ==========
const header = document.querySelector('.header');
const navMenu = document.querySelector('.nav-menu');
const navLinks = document.querySelectorAll('.nav-menu a');
const hamburger = document.querySelector('.hamburger');
const themeToggle = document.querySelector('.theme-toggle');
const scrollTopButton = document.querySelector('.scroll-top');
const typingElement = document.querySelector('.hero-typing');
const filters = document.querySelector('.filters');
const projectsContent = document.querySelector('.projects-content');
const contactForm = document.querySelector('.contact-form');
const formSuccess = document.querySelector('.form-success');

// ========== 3. 다크 모드: 클릭 → state.theme 변경 → 화면 전체 색 변경 ==========
const renderTheme = () => {
  document.documentElement.dataset.theme = state.theme; // <html data-theme="dark">
  themeToggle.textContent = state.theme === 'dark' ? '라이트 모드' : '다크 모드';
};

const getInitialTheme = () => {
  const savedTheme = localStorage.getItem('theme');
  if (savedTheme) return savedTheme; // 직접 고른 값이 우선
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  return prefersDark ? 'dark' : 'light'; // 고른 적 없으면 시스템 설정
};

themeToggle.addEventListener('click', () => {
  state.theme = state.theme === 'dark' ? 'light' : 'dark';
  localStorage.setItem('theme', state.theme);
  renderTheme();
});

// ========== 4. 햄버거 메뉴: 클릭 → state.menuOpen 변경 → 메뉴 표시/숨김 ==========
const renderMenu = () => {
  // toggle의 두 번째 값이 true면 클래스를 붙이고 false면 뗀다
  navMenu.classList.toggle('active', state.menuOpen);
  hamburger.classList.toggle('active', state.menuOpen);
  hamburger.setAttribute('aria-expanded', state.menuOpen);
  hamburger.setAttribute('aria-label', state.menuOpen ? '메뉴 닫기' : '메뉴 열기');
};

hamburger.addEventListener('click', () => {
  state.menuOpen = !state.menuOpen;
  renderMenu();
});

// 메뉴를 고르면 닫는다. 부드러운 이동은 CSS의 scroll-behavior가 담당한다
navLinks.forEach((link) => {
  link.addEventListener('click', () => {
    state.menuOpen = false;
    renderMenu();
  });
});

// ========== 5. 스크롤: 헤더 배경, 위로 버튼 ==========
const renderScroll = () => {
  header.classList.toggle('scrolled', window.scrollY >= NAV_CHANGE_Y);
  scrollTopButton.classList.toggle('visible', window.scrollY >= SCROLL_TOP_Y);
};

window.addEventListener('scroll', renderScroll);
scrollTopButton.addEventListener('click', () => window.scrollTo({ top: 0 }));

// ========== 6. 스크롤 애니메이션 ==========
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(({ isIntersecting, target }) => {
    if (!isIntersecting) return;
    target.classList.add('visible');
    revealObserver.unobserve(target); // 한 번만 실행
  });
}, { threshold: REVEAL_THRESHOLD });

document.querySelectorAll('[data-reveal]').forEach((element) => {
  element.classList.add('reveal');
  revealObserver.observe(element);
});

// ========== 7. 타이핑 효과 ==========
const startTyping = () => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

  const fullText = typingElement.textContent;
  let length = 0;
  typingElement.textContent = '';

  const timer = setInterval(() => {
    length += 1;
    typingElement.textContent = fullText.slice(0, length);
    if (length === fullText.length) clearInterval(timer);
  }, TYPING_SPEED);
};

// ========== 8. 프로젝트: API 호출 → state.projects 변경 → 목록 다시 그리기 ==========

// 외부 데이터를 innerHTML에 넣기 전에 <, > 같은 문자를 일반 글자로 바꾼다 (XSS 방지)
const escapeHtml = (text) => {
  const element = document.createElement('div');
  element.textContent = text;
  return element.innerHTML.replaceAll('"', '&quot;');
};

// 저장소 객체 1개 → 카드 HTML 1개. 필요한 값만 구조분해 할당으로 꺼낸다
const createCard = ({ name, description, html_url, stargazers_count, language, pushed_at }) => `
  <article class="project-card">
    <h3><a href="${escapeHtml(html_url)}" target="_blank" rel="noopener">${escapeHtml(name)}</a></h3>
    <p>${escapeHtml(description ?? '설명이 없는 저장소입니다.')}</p>
    <div class="project-meta">
      <span>${escapeHtml(language ?? '언어 정보 없음')}</span>
      <span>별 ${stargazers_count}개</span>
      <span>${new Date(pushed_at).toLocaleDateString('ko-KR')}</span>
    </div>
  </article>
`;

const renderFilters = () => {
  const { status, repos, filter } = state.projects;
  // Set은 중복을 없앤다. filter(Boolean)은 언어가 null인 저장소를 뺀다
  const languages = [...new Set(repos.map(({ language }) => language).filter(Boolean))];

  if (status !== 'success' || languages.length === 0) {
    filters.innerHTML = '';
    return;
  }

  filters.innerHTML = ['전체', ...languages].map((language) => `
    <button class="filter-button ${language === filter ? 'active' : ''}" type="button"
      data-language="${escapeHtml(language)}" aria-pressed="${language === filter}">${escapeHtml(language)}</button>
  `).join('');
};

const renderProjects = () => {
  const { status, repos, filter, errorDetail } = state.projects;
  renderFilters();

  if (status === 'loading') {
    projectsContent.innerHTML = `
      <div class="status"><div class="spinner"></div><p>로딩 중...</p></div>`;
    return;
  }

  if (status === 'error') {
    projectsContent.innerHTML = `
      <div class="status">
        <p>프로젝트를 불러올 수 없습니다.</p>
        <p class="status-detail">${escapeHtml(errorDetail)}</p>
        <button class="button retry-button" type="button">다시 시도</button>
      </div>`;
    return;
  }

  const visibleRepos = repos.filter(({ language }) => filter === '전체' || language === filter);

  if (visibleRepos.length === 0) {
    projectsContent.innerHTML = `
      <div class="status"><p>표시할 프로젝트가 없습니다.</p></div>`;
    return;
  }

  projectsContent.innerHTML = `<div class="project-grid">${visibleRepos.map(createCard).join('')}</div>`;
};

const getErrorDetail = (status) => {
  if (status === 403 || status === 429) return 'GitHub 요청 한도를 넘었습니다. 최대 1시간 뒤에 다시 시도하세요.';
  if (status === 404) return 'GitHub 아이디를 찾을 수 없습니다. js/main.js의 GITHUB_USERNAME을 확인하세요.';
  return `GitHub 서버가 오류를 보냈습니다. (${status})`;
};

const loadProjects = async () => {
  state.projects = { status: 'loading', repos: [], filter: '전체', errorDetail: '' };
  renderProjects();

  try {
    const response = await fetch(`https://api.github.com/users/${GITHUB_USERNAME}/repos?sort=pushed&per_page=100`);

    // fetch는 403, 404여도 catch로 가지 않으므로 직접 확인한다
    if (!response.ok) {
      state.projects.status = 'error';
      state.projects.errorDetail = getErrorDetail(response.status);
    } else {
      state.projects.repos = await response.json();
      state.projects.status = 'success';
    }
  } catch (error) {
    // 인터넷이 끊기는 등 응답 자체를 못 받은 경우
    console.error(error);
    state.projects.status = 'error';
    state.projects.errorDetail = '인터넷 연결을 확인하고 다시 시도하세요.';
  }

  renderProjects();
};

// 필터·재시도 버튼은 나중에 생기므로, 항상 있는 부모에 이벤트를 건다 (이벤트 위임)
filters.addEventListener('click', (event) => {
  const button = event.target.closest('.filter-button');
  if (!button) return;
  state.projects.filter = button.dataset.language;
  renderProjects();
});

projectsContent.addEventListener('click', (event) => {
  if (event.target.closest('.retry-button')) loadProjects();
});

// ========== 9. 폼: 입력·제출 → state.form 변경 → 에러 표시/숨김 ==========
const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/; // 글자@글자.글자
const formFields = contactForm.querySelectorAll('input, textarea');

// 문제가 있으면 에러 문장을, 없으면 빈 문자열을 돌려준다
const validateField = ({ name, value }) => {
  const labels = { name: '이름을', email: '이메일을', message: '메시지를' };
  if (value.trim() === '') return `${labels[name]} 입력하세요.`;
  if (name === 'email' && !EMAIL_PATTERN.test(value.trim())) {
    return '이메일 형식이 올바르지 않습니다. 예: name@example.com';
  }
  return '';
};

const renderForm = () => {
  const { errors, submitted } = state.form;

  formFields.forEach((field) => {
    const message = errors[field.name] ?? '';
    field.closest('.field').classList.toggle('invalid', message !== '');
    field.setAttribute('aria-invalid', message !== '');
    document.querySelector(`#${field.name}-error`).textContent = message;
  });

  formSuccess.textContent = submitted
    ? '입력이 확인되었습니다. 연습용 폼이라 실제로 전송되지는 않습니다.'
    : '';
};

contactForm.addEventListener('submit', (event) => {
  event.preventDefault(); // 페이지가 새로고침되는 기본 동작을 막는다

  formFields.forEach((field) => {
    state.form.errors[field.name] = validateField(field);
  });

  const firstInvalid = [...formFields].find(({ name }) => state.form.errors[name] !== '');
  state.form.submitted = !firstInvalid;
  renderForm();

  if (firstInvalid) {
    firstInvalid.focus();
  } else {
    contactForm.reset();
  }
});

// 이미 에러가 뜬 필드는 고치는 동안 바로 다시 검사한다
contactForm.addEventListener('input', ({ target }) => {
  state.form.submitted = false;
  if (state.form.errors[target.name]) {
    state.form.errors[target.name] = validateField(target);
  }
  renderForm();
});

// ========== 10. 시작 ==========
state.theme = getInitialTheme();
renderTheme();
renderScroll();
startTyping();
loadProjects();
