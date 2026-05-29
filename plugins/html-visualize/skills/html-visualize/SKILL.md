---
name: html-visualize
description: 현재 대화 맥락의 task 내용을 시각적으로 이해하기 쉬운 single-file HTML로 변환하여 임시 디렉토리에 저장 후 브라우저로 자동 오픈하는 스킬. Thariq Shihipar의 "HTML이 Markdown보다 효과적" 컨셉 기반. 콘텐츠 유형을 자동 판별해 Thariq 20개 카테고리 중 적절한 템플릿을 적용. 영구 저장 X, 일회성 시각화 용도. "/html-visualize:html-visualize", "html로 보여줘", "시각화해줘" 요청에 사용.
---

# html-visualize

현재 대화 맥락의 작업 내용을 **single-file HTML**로 시각화하여 임시 디렉토리에 저장하고 브라우저로 즉시 열어 사용자가 직관적으로 이해할 수 있게 한다.

영구 저장이 아닌 **일회성 이해 보조 도구**다. macOS / Linux / Windows를 자동으로 감지해 OS별 임시 디렉토리에 저장하고 그 OS의 기본 브라우저 오픈 명령을 사용한다.

## 환경 세팅

OS는 **자동 감지** (macOS / Linux / Windows). 필요하면 아래 환경변수로 override 가능. 평소 셸 설정(`~/.zshrc`, `~/.bashrc` 등)에 한 번만 export 해두면 된다.

| 환경변수 | 기본값 | 설명 |
|----------|--------|------|
| `HTML_VISUALIZE_DIR` | OS별 temp dir (아래 표) | HTML 저장 디렉토리. 영구 보관하려면 `~/html-viz` 같은 경로로 변경. |
| `HTML_VISUALIZE_AUTO_OPEN` | `1` | `0`이면 브라우저 자동 오픈 생략하고 경로만 출력. |

### OS별 기본 동작

| OS | 기본 temp dir | 자동 오픈 명령 |
|----|---------------|----------------|
| macOS | `/tmp` | `open "<file>"` |
| Linux | `/tmp` | `xdg-open "<file>"` |
| Windows (Git Bash / MSYS) | `${TEMP:-${TMP:-/tmp}}` | `start "" "<file>"` |

Windows는 Claude Code 기본 셸인 Git Bash / MSYS 가정. 순수 cmd/PowerShell 환경은 미검증.

## Input

스킬 인자 없음. **현재 대화 맥락을 Claude가 자동 판단**하여 무엇을 시각화할지 결정한다.

판단 기준:
- 직전 assistant 응답의 핵심 내용
- 현재 턴에서 사용자가 논의 중인 주제
- 명시적으로 "이 부분만"이라는 신호가 있으면 그 부분 우선
- 애매하면 직전 응답 1개를 기본값으로

## Execution Flow

> **중요**: 단계별로 TaskCreate로 등록하여 진행 추적할 것. 특히 콘텐츠 유형 판별과 템플릿 선택 단계는 빠뜨리지 말 것.

### Step 0: OS 감지 및 환경 변수 읽기

이후 모든 단계에서 사용할 `PLATFORM`, `VIZ_DIR`, `AUTO_OPEN`, `OPEN_CMD` 값을 결정한다.

```bash
# 1. OS 감지
if [ "$OS" = "Windows_NT" ] || uname -s 2>/dev/null | grep -qE '^(MINGW|MSYS|CYGWIN)'; then
  PLATFORM=windows
  DEFAULT_DIR="${TEMP:-${TMP:-/tmp}}"
  OPEN_CMD='start ""'
elif [ "$(uname -s 2>/dev/null)" = "Darwin" ]; then
  PLATFORM=macos
  DEFAULT_DIR=/tmp
  OPEN_CMD=open
else
  PLATFORM=linux
  DEFAULT_DIR=/tmp
  OPEN_CMD=xdg-open
fi

# 2. 사용자 override 적용
VIZ_DIR="${HTML_VISUALIZE_DIR:-$DEFAULT_DIR}"
AUTO_OPEN="${HTML_VISUALIZE_AUTO_OPEN:-1}"

# 3. 디렉토리 보장
mkdir -p "$VIZ_DIR"
```

이 값들을 이후 단계에서 그대로 사용한다.

### Step 1: 시각화 대상 결정

현재 대화 맥락에서 시각화할 핵심 콘텐츠를 결정한다. 콘텐츠가 길거나 여러 주제가 섞여 있으면 **가장 시각화 효과가 큰 것 하나**를 골라 집중한다. 다른 부분은 무리해서 포함하지 않는다.

### Step 2: 콘텐츠 유형 판별 → Thariq 20 카테고리 매핑

콘텐츠 성격을 분석하여 아래 20 카테고리 중 가장 적합한 것 1개 또는 하이브리드(최대 2개)로 결정한다.

#### 2.1. Exploration (탐색·비교)

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **exploration-code-approaches** | 코드 접근법 여러 안 비교 | side-by-side 레이아웃, 인라인 주석 |
| **exploration-visual-designs** | 디자인 시안 비교 | 실시간 렌더링, 스타일 변형 |

#### 2.2. Code Review·이해

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **code-review-pr** | PR diff/이슈 정리 | 마진 노트, severity 태그, 파일 경로 |
| **code-understanding** | 모듈/아키텍처 설명 | 박스+화살표, 하이라이팅 |
| **pr-writeup** | 코드 변경 내러티브 | 파일별 투어, before/after 코드 블록 |

#### 2.3. 디자인 시스템·프로토타입

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **design-system** | 색상/토큰/스와치 정리 | 색상 렌더링, 복사 가능 토큰 |
| **component-variants** | 컴포넌트 상태 카탈로그 | 그리드, 변형(state) 표시 |
| **prototype-animation** | 애니메이션 튜닝 | CSS 트랜지션, 슬라이더 |
| **prototype-interaction** | 클릭 가능 프로토타입 | 멀티 스크린, JS 내비 |

#### 2.4. 발표·다이어그램

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **slide-deck** | 핵심 메시지 발표 | 섹션 분할, 키보드 내비 |
| **svg-illustrations** | 개념 일러스트 | 인라인 SVG |
| **flowchart-diagram** | 프로세스/파이프라인 | SVG 플로우차트, 클릭 가능 노드 |

#### 2.5. 리포트·문서

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **status-report** | 진행 상황/주간 업데이트 | 차트, 색상 강조, 표 |
| **incident-report** | 포스트모템/버그 분석 | 타임라인, 로그 발췌, 체크리스트 |
| **research-feature-explainer** | 기능/스킬 문서화 | 접기 섹션, 탭, 용어집 |
| **research-concept-explainer** | 개념 설명 | 호버 링크, 인터랙티브 예시 |
| **implementation-plan** | 프로젝트 계획 | 타임라인, 리스크 표, 마일스톤 |

#### 2.6. Mini Editors (소형 도구)

| 카테고리 | 적용 시점 | 핵심 HTML 기능 |
|----------|----------|----------------|
| **editor-triage-board** | 티켓/태스크 정리 | 드래그앤드롭, export 버튼 |
| **editor-feature-flags** | 설정/플래그 검토 | 토글, 의존성 경고, diff |
| **editor-prompt-tuner** | 프롬프트 템플릿 편집 | 라이브 변수 렌더링 |

#### 2.7. 매핑 규칙

- 콘텐츠가 명백히 한 카테고리에 속하면 그것 단독 사용
- 두 성격이 섞여 있으면 하이브리드 (예: code-understanding + flowchart-diagram)
- 어느 카테고리에도 안 맞으면 **research-concept-explainer**를 기본값으로

### Step 3: HTML 생성

선택한 카테고리에 맞게 HTML을 작성한다. 다음 제약을 **엄수**한다.

#### 3.1. 구조 제약

- **Single-file**: HTML 1개 파일. 별도 CSS/JS 파일 X.
- **Inline styles + inline scripts**: `<style>` 블록과 `<script>` 블록을 `<head>` 또는 `<body>` 안에 직접 작성.
- **외부 의존성 0**: CDN(Tailwind/Chart.js/D3 등) 사용 금지. 모든 시각화는 vanilla HTML/CSS/SVG/JS로.
- **로컬에서 더블클릭으로 열림**: 인터넷 없어도 완전히 동작해야 함.

#### 3.2. 테마 제약

- **라이트 테마 고정**: 배경 흰색/연한 회색, 텍스트 진한 색.
- `prefers-color-scheme` media query 추가 금지.
- 강조색은 1~2개 채택 (예: 파랑 #0366d6, 노랑 #d4a017).

#### 3.3. 시각화 품질 기준

- **밀도**: 정보를 빽빽이 넣되 위계가 명확해야 함. 한 화면 안에서 핵심이 즉시 보이게.
- **타이포그래피**: `font-family: -apple-system, BlinkMacSystemFont, sans-serif`.
- **레이아웃**: 최대 너비 760~960px 중앙 정렬 기본. 비교/대시보드 유형은 풀와이드 허용.
- **색상 강조**: severity, status, 변경 사항 등을 색으로 즉시 구분 가능하게.
- **인터랙티브**: 콘텐츠 성격상 유용하면 적극 활용 (접기/필터/토글/탭). 단 과시용 인터랙션 금지.

#### 3.4. SVG/다이어그램

플로우차트·아키텍처·관계도는 **인라인 SVG**로 그린다. ASCII 아트나 텍스트 박스로 대체하지 않는다.

### Step 4: 파일 저장

- **경로**: `$VIZ_DIR/{slug}-{YYYYMMDD-HHMMSS}.html` (Step 0에서 결정된 디렉토리)
- **slug 규칙**: 콘텐츠 핵심을 담은 kebab-case 영문 (한글 슬러그 금지 — URL 인코딩 회피). 최대 50자.
- **예시**:
  - macOS/Linux: `/tmp/html-vs-markdown-summary-20260512-143052.html`
  - Windows: `${TEMP}/html-vs-markdown-summary-20260512-143052.html` (보통 `C:/Users/<user>/AppData/Local/Temp/...`)

### Step 5: 브라우저 자동 오픈

`AUTO_OPEN`이 `0`이 아니면 생성 직후 Step 0에서 결정한 `OPEN_CMD`로 OS 기본 브라우저에서 자동으로 연다.

```bash
# macOS:   open "$VIZ_DIR/<file>.html"
# Linux:   xdg-open "$VIZ_DIR/<file>.html"
# Windows: start "" "$VIZ_DIR/<file>.html"
eval "$OPEN_CMD \"$VIZ_DIR/<file>.html\""
```

`HTML_VISUALIZE_AUTO_OPEN=0`이면 오픈 생략하고 Step 6에서 경로만 출력한다.

### Step 6: 사용자에게 보고

다음 정보를 출력한다:
- 생성된 파일 경로
- 선택한 카테고리 (Thariq 20 중)
- 시각화 대상 (어떤 부분을 변환했는지 한 줄)
- 자동 정리 안내 (기본 temp dir 사용 시에만, 커스텀 디렉토리면 생략):
  - macOS: "재부팅 후 3일 경과 시 자동 정리"
  - Linux: "OS/배포판 정책에 따름 (대개 재부팅 시 정리)"
  - Windows: "디스크 정리 도구로 명시적 정리 전까지 유지"

## 주의사항

- **영구 보관 금지**: 사용자가 보관을 원하면 `HTML_VISUALIZE_DIR`를 영구 경로로 바꾸도록 안내. 스킬 자체는 임시 시각화만 담당.
- **콘텐츠 보존**: 시각화 과정에서 핵심 정보 누락 금지. 가독성을 위한 재배치는 OK, 사실 변형은 NG.
- **민감 정보**: 토큰/비밀번호/개인정보가 맥락에 있으면 시각화에 그대로 노출하지 말 것. 마스킹 또는 제외.
- **slug 중복**: 같은 초 안에 두 번 호출되면 timestamp 뒤에 `-2` 등 접미사 추가.
- **JS 의존도**: 핵심 정보는 JS 없이도 보여야 함. 인터랙션은 enhancement.

## 예시 시나리오

| 사용자 맥락 | 선택 카테고리 | 시각화 포커스 |
|-------------|---------------|---------------|
| 방금 PR 리뷰 코멘트 정리받음 | code-review-pr | severity별 카드, 파일 경로, 제안 fix |
| 새 기능 아키텍처 설명 받음 | code-understanding + flowchart-diagram | 모듈 박스 + 데이터 흐름 SVG |
| 두 라이브러리 비교 분석 받음 | exploration-code-approaches | side-by-side 표, 장단점 |
| 인시던트 원인 분석 받음 | incident-report | 타임라인, 로그, 액션 아이템 |
| 학습 개념 설명 받음 | research-concept-explainer | 접기 섹션, 예시, 용어 호버 |
| 프로젝트 계획 받음 | implementation-plan | 마일스톤 타임라인, 리스크 표 |
