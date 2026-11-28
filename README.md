# week1-intro-portfolio

## 1. Project Title

week1-intro-portfolio

## 2. 프로젝트 소개

이 프로젝트는 `순수 HTML/CSS/JavaScript`로 만든 반응형 개인 포트폴리오입니다.  
React/Vue 같은 프레임워크 없이 **시맨틱 마크업**, **DOM 선택/이벤트**, **상태 관리 패턴**, **비동기 API 연동**을 학습하기 위한 구성입니다.  

## 3. 주요 기능

구현된 기능만 정리했습니다.

- Responsive Web
- Semantic HTML
- Hamburger Menu
- Smooth Scroll
- Scroll Top
- Header Scroll Effect
- Dark Mode
- localStorage
- IntersectionObserver
- Contact Form Validation
- GitHub REST API
- Loading State
- Success State
- Error State
- Empty State
- Retry
- GitHub Project Language Filter

## 4. 기술 스택

- HTML5
- CSS3
- JavaScript ES6+
- GitHub REST API
- GitHub Pages

React, Vue, Angular, jQuery 등은 사용하지 않았습니다.

CSS는 색상, 글꼴, 간격, 모서리, 전환 시간을 변수로 관리합니다. 본문은 `--font-body`를 사용하고 버튼과 입력창은 같은 글꼴을 상속합니다.

주요 토큰을 변경할 때는 다음 컴포넌트를 함께 확인합니다.

| 토큰 | 영향을 받는 영역 |
| --- | --- |
| `--color-bg` | 페이지 배경, 배경색을 혼합하는 헤더·기술 배지 |
| `--color-surface` | 헤더, 모바일 메뉴, 카드, 입력창, 프로젝트 상태 영역 |
| `--color-text`, `--color-muted` | 본문·내비게이션·입력 글자, 소개 보조 문구 |
| `--color-primary`, `--color-primary-hover`, `--color-on-primary` | 버튼, 선택된 언어 필터, 포커스 표시, 현재 메뉴 밑줄, 로딩 표시 |
| `--color-error` | 폼 오류 문구와 잘못된 입력의 테두리 |
| `--color-border` | 헤더·메뉴·카드·입력창·프로필 이미지·푸터 테두리 |
| `--space-*` | 메뉴·CTA·기술 목록·카드·폼·푸터의 간격과 여백 |

특히 색상을 바꿀 때는 기본 상태뿐 아니라 hover, 포커스, 선택 상태, 오류 상태와 두 테마를 함께 확인해야 합니다.

## 5. 프로젝트 구조

```
codyssey-week1-intro-portfolio/
├─ .gitignore
├─ MISSION_NOTES.txt
├─ README.md
├─ index.html
├─ css/
│  └─ style.css
├─ images/
│  ├─ profile-placeholder.svg
│  ├─ screenshot-desktop.png
│  ├─ screenshot-mobile.png
│  ├─ screenshot-dark.png
│  └─ screenshot-*.png.jpg (이전 캡처 원본)
└─ js/
   ├─ main.js
   ├─ theme.js
   ├─ github.js
   └─ form.js
```

각 스크립트는 공통 UI, 테마, 프로젝트 API, 폼을 따로 담당합니다. 일반 스크립트로 실행하므로 `themeState`, `projectState`, `formState`처럼 이름을 구분해 전역 선언 충돌을 피합니다. 현재는 기능별 이벤트와 상태 흐름을 쉽게 따라갈 수 있는 분리를 사용하며, 기능이 커지고 공유 코드가 생기면 ES 모듈로 추출할 수 있습니다.

ES 모듈을 적용한다면 먼저 각 기능 파일의 상태와 렌더 함수를 내부에 숨기고 초기화 함수만 공개합니다. `escapeHTML` 같은 유틸은 여러 기능에서 실제로 재사용할 때 별도 모듈로 옮깁니다. 마지막으로 진입 파일이 각 초기화 함수를 호출하도록 구성합니다. 이 모듈 전환은 현재 구현에 포함되지 않습니다.

## 6. Semantic HTML 설계

- `header`: 사이트 전체 상단 네비게이션과 테마/메뉴 조작권을 담는 영역.
- `nav`: 섹션 이동 링크를 묶고, 현재 위치에 해당하는 링크의 `aria-current="location"`을 시각적 밑줄과 화면 읽기 도구 안내에 함께 사용.
- `main`: 페이지 핵심 콘텐츠를 감싸는 주 영역.
- `section`: 홈/소개/기술/프로젝트/문의를 논리적으로 나누어 구획화.
- `article`: 소개 본문, 프로젝트 카드 내부 블록 같은 독립적 콘텐츠 단위를 표현.
- `footer`: 저작권, 소셜 링크 등 페이지 하단 메타 정보를 담는 영역.

상호작용은 실제 `<button>`과 `<a>`로 구현하고, 의미 있는 이미지에는 `alt`, 폼에는 연결된 `label`과 오류 설명을 제공합니다. 키보드 포커스는 `:focus-visible`로 표시합니다. 수동 확인 시에는 `Tab` 순서와 숨겨진 메뉴 링크의 포커스 진입 여부를 점검합니다.

### 스크린리더 확인 방법

아래는 NVDA 등 화면 읽기 도구로 실행할 수 있는 수동 시나리오입니다. 실제 스크린리더 시험 결과는 아직 기록하지 않았으며, 안내의 정확한 표현은 도구에 따라 달라질 수 있습니다.

| 대상 | 확인 순서 | 기대 결과 |
| --- | --- | --- |
| 주요 메뉴 | 내비게이션 landmark로 이동하고 링크 탐색 | 주요 메뉴 이름과 현재 섹션 링크의 현재 위치가 전달됨 |
| 모바일 메뉴 | 메뉴 버튼에 포커스, 열기, `Escape`로 닫기 | 열림/닫힘 상태를 읽고 닫은 뒤 버튼으로 포커스가 돌아옴 |
| 테마 버튼 | 버튼 이름을 읽고 클릭 | 다음에 전환할 모드가 이름에 드러나며 클릭 뒤 이름이 바뀜 |
| 프로필 이미지 | 이미지 탐색 | 사람의 실루엣으로 표시한 기본 프로필 이미지라고 안내함 |
| 문의 폼 | label 확인, 빈 상태 제출, 입력 수정 | 필드 이름·오류 설명·invalid 상태가 연결되고 첫 오류 필드로 이동함 |
| 프로젝트 상태 | 로딩, 오류, 빈 결과를 각각 확인 | `role="status"`/`aria-live` 영역의 상태 변경이 전달됨 |

### 라이트/다크 색 대비

다크모드는 밝은 버튼 배경에 어두운 글자색을 사용하고 오류색도 별도로 조정합니다. 일반 텍스트는 최소 4.5:1, 큰 텍스트는 최소 3:1을 기준으로 삼습니다. [WCAG 2.2 텍스트 대비 기준](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

다음은 2026-09-28에 CSS의 색상값으로 계산한 주요 조합의 대비비입니다. sRGB를 상대 휘도로 변환한 뒤 `(밝은 휘도 + 0.05) / (어두운 휘도 + 0.05)`로 산출했습니다. 표시는 반올림하지만 기준 충족 여부는 반올림 전 값으로 판단했습니다. 브라우저 캡처나 스크린리더 시험 결과는 아닙니다.

| 테마 | 글자 / 배경 | 색상값 | 계산 대비비 |
| --- | --- | --- | --- |
| Light | 본문 / 페이지 | `#1f2937` / `#f5f7fb` | 13.69:1 |
| Light | 보조 텍스트 / 페이지 | `#5b6578` / `#f5f7fb` | 5.47:1 |
| Light | 버튼 글자 / 기본 버튼 | `#ffffff` / `#2563eb` | 5.17:1 |
| Light | 버튼 글자 / 강조·hover 버튼 | `#ffffff` / `#1e4fd1` | 6.79:1 |
| Light | 오류 글자 / 페이지 | `#dc2626` / `#f5f7fb` | 4.5028:1 |
| Dark | 본문 / 페이지 | `#f8fafc` / `#0f172a` | 17.06:1 |
| Dark | 보조 텍스트 / 페이지 | `#94a3b8` / `#0f172a` | 6.96:1 |
| Dark | 버튼 글자 / 기본 버튼 | `#0f172a` / `#60a5fa` | 7.02:1 |
| Dark | 버튼 글자 / 강조·hover 버튼 | `#0f172a` / `#93c5fd` | 9.90:1 |
| Dark | 오류 글자 / 페이지 | `#f87171` / `#0f172a` | 6.45:1 |

이 조합들은 일반 텍스트 기준을 충족합니다. 다만 라이트 오류색은 여유가 작으므로 향후 색상 변경 시 5:1 이상을 개선 목표로 삼습니다. 카드·입력창의 다른 배경, 반투명 헤더, 혼합색, 포커스 표시까지 전체 페이지가 검증됐다는 뜻은 아니며, 해당 영역은 브라우저의 실제 계산색으로 추가 확인해야 합니다.

## 7. Flexbox vs Grid

내비게이션은 `Flexbox`로 배치합니다. 768px부터 메뉴의 왼쪽 자동 여백이 남는 폭을 차지해 로고는 왼쪽에, 메뉴 링크와 테마 버튼은 오른쪽에 모입니다.

Grid로 내비게이션을 만들 수도 있지만, 항목 길이가 다른 한 줄 정렬에는 Flexbox가 더 단순합니다. 반대로 Flexbox만으로 프로젝트 카드를 배치하면 여러 행의 열 정렬과 카드 폭을 따로 관리해야 합니다.

Projects는 행과 열로 카드를 배치하므로 `CSS Grid`를 사용합니다. `auto-fit + minmax`로 가용 폭에 맞춰 열 수를 조정하고, 미디어쿼리에서는 카드의 최소 폭을 바꿉니다. 이 선택 이유는 해당 CSS 선언 옆에도 짧게 적었습니다.

## 8. 상태 관리 패턴

### Theme

Theme Toggle Click  
→ `themeState` 변경  
→ `localStorage` 저장  
→ `renderTheme()`  
→ `data-theme` 변경

테마 전환은 각 요소의 색을 JavaScript로 직접 바꾸지 않습니다. CSS 색상 변수만 루트 테마에 따라 바뀌고, 배경과 글자색은 짧게 전환됩니다. `prefers-reduced-motion`에서는 전환 시간을 사실상 없앱니다.

테마 우선순위는 **저장된 사용자 선택 → 기본 light**입니다. 저장값이 `light`/`dark`가 아니면 light로 시작하며, 시스템의 `prefers-color-scheme`은 현재 읽거나 자동 동기화하지 않습니다. 앞으로 시스템 선호도를 지원하더라도 명시적인 사용자 선택을 우선하고, 저장된 선택이 없을 때만 시스템 선호도를 적용하는 정책을 사용할 수 있습니다.

### Projects

`fetchProjects()`  
→ `loading`  
→ GitHub API 요청  
→ `success / empty / error`  
→ 언어 버튼 생성

`언어 필터 버튼 click`  
→ `selectedLanguage` 변경  
→ `repositories.filter()`  
→ `renderProjects()`

### Form

`input`  
→ `formState.values`  
→ validation  
→ `formState.errors`  
→ render (`renderErrors()`)

폼은 입력값과 오류를 따로 관리하고, 성공 후에는 DOM 입력값과 상태를 함께 초기화합니다. 핵심 상태 변경과 렌더링 지점에는 흐름을 설명하는 짧은 주석을 남겼습니다. 개발 중 상태 확인은 DevTools에서 할 수 있으며, 상시 상태 로깅은 넣지 않았습니다.

### 상태 접근과 갱신 규칙

- 각 상태의 변경 책임은 해당 기능 파일에 두고 다른 기능 파일에서 직접 수정하지 않습니다.
- 테마는 `setTheme()`, 프로젝트는 요청·필터 처리 함수, 폼은 입력·검증 함수에서 값을 변경한 뒤 해당 렌더 함수를 호출합니다.
- 화면 표시와 연결된 값은 DOM과 상태를 따로 갱신하지 않습니다. 폼 초기화도 두 값을 함께 맞춥니다.
- 기능 간 상태 공유가 필요해지면 전체 객체를 공개하기보다 읽기 함수와 목적별 변경 함수를 공개합니다. 현재는 기능 사이의 공유 상태가 없습니다.

프로젝트의 주요 상태 전이는 다음과 같습니다. 재시도는 같은 요청 함수를 호출하므로 다시 loading에서 시작합니다.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> loading: fetchProjects()
    loading --> success: 저장소 있음
    loading --> empty: 저장소 없음
    loading --> error: HTTP / 네트워크 / 응답 오류
    error --> loading: 수동 다시 시도
    success --> success: 언어 선택 후 필터링과 렌더링
```

## 9. JavaScript 학습 요소

구현에서 사용된 핵심 문법/기법:

- `querySelector`
- `querySelectorAll`
- `addEventListener`
- `classList`
- `textContent`
- `innerHTML`
- arrow function
- destructuring
- template literal
- `map`
- `forEach`
- `fetch`
- `async/await`
- `try/catch`

이벤트는 각 기능 파일에서 `addEventListener`로 직접 등록합니다. 요소 수가 적어 공통 이벤트 바인더보다 기능의 시작점이 드러나는 구성을 택했습니다. 실제 중복이 늘어날 때 공통 유틸로 추출할 수 있습니다.

공통 바인더는 여러 기능에서 같은 대상 선택·이벤트 연결·해제 패턴이 반복될 때 도입합니다. 동적으로 생성되는 요소가 많아지면 부모 요소의 이벤트 위임도 검토하되, 서로 다른 기능의 이벤트를 무조건 하나로 묶지는 않습니다.

## 10. Interaction 기준값

- Header background 변경: `60px`
- Scroll Top button 표시: `300px`
- IntersectionObserver threshold: `0.2`
- Breakpoints: `768px`, `1024px`

모바일을 기본으로 작성하고 768px·1024px에서 레이아웃을 확장합니다. 각 미디어쿼리에는 변경 내용을 주석으로 적었습니다.

| 화면 폭 | 수동으로 확인할 동작 | 통과 기준 |
| --- | --- | --- |
| 375px | 메뉴 열기·닫기, 카드·폼·CTA 확인 | 메뉴 버튼 표시, 닫힌 메뉴 링크는 숨김, 카드 한 열, CTA 겹침 없음 |
| 768px | 가로 메뉴와 About 배치 확인 | 메뉴 버튼 숨김, 링크·테마 버튼 겹침 없음, About 이미지와 본문 두 열 |
| 1024px | 섹션 여백과 카드 폭 확인 | 넓어진 여백 적용, 카드가 최소 폭을 유지하며 다음 행으로 배치됨 |
| 1440px | 컨테이너와 카드 열 확인 | 컨테이너 최대 폭 유지, 내용이 화면 양끝까지 과도하게 늘어나지 않음 |

모든 폭에서 가로 스크롤, 이미지 넘침, CTA 겹침도 확인합니다. 메뉴 버튼은 `Enter`/`Space`로 조작하고, 열린 메뉴에서 `Escape`를 누르면 메뉴를 닫고 버튼으로 포커스를 돌립니다. `aria-expanded`와 `aria-label`은 메뉴의 열림 상태에 맞춰 갱신합니다.

각 폭에서 라이트/다크를 바꾸고 확대율 100%에서 확인한 뒤, 767→768px·1023→1024px 경계를 넘어가며 메뉴와 카드 배치가 바뀌는지도 확인합니다. 이 표는 수동 재현 절차이며 자동 레이아웃 테스트 스크립트는 없습니다.

메뉴 버튼은 현재 텍스트로 표시하며 아이콘 전환 애니메이션은 없습니다. 아이콘을 추가한다면 열림/닫힘을 모양으로 구분하되 버튼의 접근 가능한 이름과 `aria-expanded`를 유지합니다. 장식 아이콘은 화면 읽기 도구에서 숨기고, 애니메이션은 `prefers-reduced-motion`에서 생략하는 설계가 적절합니다.

## 11. GitHub API

요청 URL:
`https://api.github.com/users/SSUNOWL/repos`

적용 내용:

- `fetch` + `async/await`로 데이터 요청 처리
- `try/catch`로 성공/실패 흐름 분리
- 상태 분기:
  - loading
  - success
  - empty
  - error
- 실패 시 `Retry` 버튼으로 재시도 가능
- 인증 토큰은 클라이언트-side에 저장하지 않음
- 미인증 요청의 GitHub rate limit 대응:
  - `403`/`429`에서 메시지 안내

`403`/`429` 응답에서는 요청 한도 가능성을 알립니다. 한도가 풀리기 전에 반복 요청하지 않도록 자동 재시도 대신 사용자가 기다렸다가 누르는 `다시 시도` 버튼을 제공합니다. 자동 재시도를 추가한다면 횟수 상한, 점진적 대기, 서버의 재시도 안내를 함께 고려해야 합니다.

현재 자동 재시도 횟수는 0회입니다. 향후 자동화를 추가한다면 네트워크 오류·일시적인 5xx만 최대 2회, 1초·2초 간격으로 재시도하는 정책을 검토합니다. 403/429는 서버가 안내하는 재시도 가능 시점까지 기다리고, 404나 응답 형식 오류는 설정·데이터 확인이 먼저이므로 자동 재시도하지 않습니다. 이 정책은 설계안이며 현재 코드의 동작은 수동 재시도입니다.

오류 종류별 현재 안내와 추가 개선 방향은 다음과 같습니다.

| 오류 종류 | 현재 안내·처리 | 추가할 수 있는 안내 |
| --- | --- | --- |
| 네트워크 연결 실패 | catch에서 브라우저 오류 메시지를 표시하고 재시도 버튼 제공 | 네트워크 연결을 확인한 뒤 다시 시도해주세요. |
| HTTP 403/429 | GitHub API 요청 한도 가능성과 대기 안내 | 서버가 제공한 정보가 있을 때 재시도 가능 시각 표시 |
| HTTP 404 | 일반 요청 오류 문구와 재시도 버튼 | GitHub 사용자 이름을 확인해주세요. |
| HTTP 5xx | 일반 요청 오류 문구와 재시도 버튼 | GitHub 서비스에 일시적인 문제가 있습니다. |
| JSON 해석 실패 | catch에서 JSON 해석 오류 메시지 표시 | 응답을 읽지 못했습니다. 잠시 후 다시 시도해주세요. |
| 배열이 아닌 응답 | 프로젝트 응답 형식이 유효하지 않다는 문구 표시 | 반복되면 API 응답 형식을 확인하도록 안내 |

추가 안내 열은 아직 구현하지 않은 개선안입니다. 정상 응답의 저장소 배열이 비어 있는 경우는 오류가 아닌 empty 상태로 처리합니다.

현재는 최신 저장소 최대 12개를 가져오므로 `filter`와 `map`으로 목록을 처리합니다. 전체 저장소를 보여줄 때는 API 페이지네이션이 필요하며, 많은 카드를 동시에 표시할 때 가상화를 검토할 수 있습니다. 자동 백오프, 페이지네이션, 가상화는 현재 구현 범위에 포함하지 않습니다.

페이지네이션을 추가하면 필요한 페이지부터 가져오고, 언어 필터가 현재 불러온 목록에만 적용되는지 전체 목록에 적용되는지 먼저 정해야 합니다. 가상화는 화면 근처 카드만 렌더링하는 방식이지만, 카드 수가 적은 현재 화면에는 필요하지 않습니다. 원본 저장소 배열은 보존하고 필터 결과만 따로 계산한다는 원칙은 유지합니다.

## 12. Form Validation

- name required
- email required
- email format (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`)
- message required
- input 실시간 검증
- submit `preventDefault`
- field error UI
- success UI

현재 제출은 **client-side validation demo**이며 실제 이메일 전송 기능은 포함하지 않습니다.
(Formspree, EmailJS, 서버 전송 로직 없음)

실제 전송을 추가한다면 입력 검증 이후 `loading` 상태로 중복 제출을 막고, 서버 응답에 따라 성공 또는 오류를 표시해야 합니다. 서버에서도 입력을 다시 검증해야 합니다.

서버 연동 시에는 `클라이언트 검증 → 전송 중 표시 → 서버 재검증 → 응답 해석 → 성공/오류 렌더링` 순서로 확장합니다. 클라이언트 검증은 빠른 피드백을 위한 것이며 우회할 수 있으므로, 서버에서도 필수값·이메일 형식·길이 제한을 검사해야 합니다. 서버의 필드 오류는 해당 오류 영역에 연결하고, 네트워크·서버 오류는 전체 상태 영역에 표시합니다. 실패하면 입력값을 보존하고 제출 버튼을 다시 활성화하며, 서버가 성공을 확인한 경우에만 폼을 초기화합니다. 현재 데모의 초기화는 로컬 검증 성공 후에 실행됩니다.

오류가 있으면 문구, `.is-invalid`, `aria-invalid`를 함께 갱신하고 첫 오류 필드에 포커스를 줍니다. 성공 문구는 실제 전송이 아닌 입력 검증 성공을 뜻합니다.

## 13. 실행 방법

1. repository를 열기 (클론이 필요할 경우 로컬에 복사)
2. VS Code로 프로젝트 폴더 열기
3. `index.html`을 열고
4. `Open with Live Server` 실행

빌드 과정은 없습니다.

## 14. GitHub Pages 배포 방법

1. GitHub Repository
2. Settings
3. Pages
4. Build and deployment
5. Source: Deploy from a branch
6. Branch: `main`
7. Folder: `/(root)`
8. Save

이 프로젝트는 정적 웹사이트이므로 별도 build action은 필요 없습니다.

## 15. Deployment URL

현재 환경의 Git origin은 아래와 같아, 실제 배포 URL은 아래와 같이 확인됩니다.

`https://SSUNOWL.github.io/codyssey-week1-intro-portfolio/`

## 16. Screenshots
### Desktop

![Desktop Screenshot](./images/screenshot-desktop.png)

### Mobile

![Mobile Screenshot](./images/screenshot-mobile.png)

### Dark Mode

![Dark Mode Screenshot](./images/screenshot-dark.png)


## 17. 배운 점

- Semantic HTML 구조를 통해 접근성과 유지보수성을 높이는 방법
- Flexbox와 Grid의 역할 분리를 통해 네비게이션/카드 레이아웃 구성
- DOM selection과 이벤트 등록 흐름 정리
- State → Render 패턴으로 UI 갱신 분리
- Async API 처리(요청 상태, 예외 처리, 재시도) 경험

