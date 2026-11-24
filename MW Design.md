---
spec: "design-md/2026-draft"
version: "1.1.0"
name: "Unified Modern Product UI — Rail-Tech & Engineering Edition"
description: >-
  Google Stitch DESIGN.md 2026 오픈소스 스펙을 기반으로, Material Design의 체계적인 토큰·상태 관리,
  Apple HIG의 직관성·접근성, Toss의 텍스트 중심 미니멀리즘 및 안티 다크패턴 원칙에
  Color Hunt 기반 '공대(엔지니어링 정밀도) + 철도 트렌드(스틸·신호기·안내 사인)' 컬러와 시각 언어를 결합한 실전 디자인 시스템.
color_reference:
  source: "https://colorhunt.co/"
  palettes:
    - "Industrial Graphite & Signal Orange: #DC5F00 / #373A40 / #686D76 / #EEEEEE"
    - "Locomotive Slate & High-Vis Orange: #233D4D / #FE7F2D / #EAECF0 / #000000"
    - "High-Speed Rail Titanium: #25343F / #BFC9D1 / #EAEFEF / #FF9B51"
tokens:
  colors:
    # Core Brand (AI 기본 파란색 배제 — 철도 스틸 슬레이트 + 신호기 오렌지 조합)
    primary: "#233D4D"            # Deep Rail Slate (기관차·레일 강철·블루프린트 감성)
    primary-hover: "#1A2E3B"
    on-primary: "#FFFFFF"
    accent: "#DC5F00"             # Signal Orange (철도 신호기·인더스트리얼 안전 포인트)
    accent-hover: "#C25100"       # White 텍스트 대비 WCAG AA(4.5:1+) 충족 톤
    on-accent: "#FFFFFF"
    light:
      background: "#FFFFFF"       # 60% — 스테이션 화이트 캔버스
      surface: "#EAEFEF"          # 30% — 레일 티타늄 그레이 (카드·섹션 구분)
      surface-subtle: "#F4F6F7"   # 입력창·보조 패널용 라이트 콘크리트 톤
      surface-elevated: "#FFFFFF" # 모달·플로팅 바 등 상위 레이어
      on-surface: "#1E262C"       # 딥 그라파이트 텍스트
      on-surface-muted: "#4F5B66" # 스틸 그레이 보조 텍스트
      on-surface-subtle: "#686D76"# 캡션·메타 데이터
      border-subtle: "rgba(35, 61, 77, 0.12)"
    dark:
      # 순수 블랙(#000000) 금지 — Deep Rail Slate(#233D4D)를 미세하게 섞은 야간 관제실 차콜 톤
      background: "#14191D"
      surface: "#1D242A"
      surface-elevated: "#25343F" # 고도가 높을수록 스틸 블루그레이 명도 상승
      on-surface: "#EAEFEF"
      on-surface-muted: "#BFC9D1"
      on-surface-subtle: "#7F8E9B"
      accent-dark: "#FF9B51"      # 다크 모드 시인성 최적화 시그널 앰버
      border-subtle: "rgba(191, 201, 209, 0.12)"
    semantic:
      # 철도 신호기(Railway Signal) 3색 체계 반영
      success: "#1B7F5C"          # 진행(Proceed) — 시그널 그린
      warning: "#D9820B"          # 주의(Caution) — 시그널 앰버
      error: "#C93B3B"            # 정지(Stop) — 시그널 레드
      info: "#3D637A"             # 안내(Wayfinding) — 스틸 블루그레이
  typography:
    font-family-sans: "'Pretendard Variable', Pretendard, -apple-system, BlinkMacSystemFont, 'Noto Sans KR', sans-serif"
    font-family-mono: "'JetBrains Mono', ui-monospace, SFMono-Regular, monospace"
    scale:
      display:  { size: "32px", weight: 700, lineHeight: 1.3,  letterSpacing: "-0.025em" }
      h1:       { size: "26px", weight: 700, lineHeight: 1.35, letterSpacing: "-0.02em" }
      h2:       { size: "22px", weight: 700, lineHeight: 1.4,  letterSpacing: "-0.015em" }
      h3:       { size: "18px", weight: 600, lineHeight: 1.45, letterSpacing: "-0.01em" }
      body-lg:  { size: "17px", weight: 400, lineHeight: 1.6,  letterSpacing: "0em" }
      body-md:  { size: "15px", weight: 400, lineHeight: 1.6,  letterSpacing: "0em" }
      body-sm:  { size: "14px", weight: 400, lineHeight: 1.55, letterSpacing: "0em" }
      label-md: { size: "13px", weight: 500, lineHeight: 1.5,  letterSpacing: "0em" }
      label-sm: { size: "12px", weight: 400, lineHeight: 1.5,  letterSpacing: "0em" }
      code-sm:  { size: "12px", weight: 500, lineHeight: 1.4,  letterSpacing: "0.02em" }
  spacing:
    base: "4px"
    scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64]
  radius:
    none: "0px"
    xs: "4px"   # 공대·철도 배지/태그용 절제된 각짐
    sm: "8px"
    md: "12px"
    lg: "16px"
    full: "9999px"
---

# DESIGN.md

이 문서는 Google Stitch `DESIGN.md` 표준 스펙(9개 섹션)을 따르며, 디자이너·개발자·AI 코딩 에이전트(Cursor, Claude Code, Copilot, Stitch 등)가 동일한 시각적·기능적 기준으로 UI를 생성하기 위한 단일 진실 공급원(Single Source of Truth)입니다.

## 1. Visual Theme & Atmosphere

- **핵심 인상:** 차분하고 정밀한 **Rail-Tech & 인더스트리얼 미니멀리즘(Text-First Product UI)**.
- **테마 키워드 (공대 + 철도 트렌드):**
  - **정밀 공학(Engineering Precision):** 불필요한 장식을 덜어내고, 계측기·설계도(Blueprint)·터미널처럼 구조와 정렬이 한눈에 읽히는 명료함.
  - **철도 안내 사인(Railway Wayfinding):** KTX·GTX·현대 도시철도의 안내 표지판과 열차 시간표처럼, 한눈에 상태와 다음 행동을 파악할 수 있는 높은 시인성과 신호 체계.
- **공통 철학 (Toss + Material + Apple HIG):**
  - **명료성(Clarity)과 절제(Deference):** 모든 시각 요소는 장식이 아니라 사용자의 이해와 행동을 돕기 위해 존재합니다.
  - **Anti-AI-Slop 원칙:** AI가 관성적으로 생성하는 패턴(기본 SaaS 파란색 `#2563EB`, 장식용 보라/파랑 그라데이션, 획일적인 3단 카드 그리드, 반복적인 섹션 공식)을 철저히 배제합니다.
  - **최신 트렌드 반영:** 무거운 그림자 대신 토널 레이어링(Tonal Elevation)을 기본으로 하되, 플로팅 내비게이션·오버레이에 한해 Apple의 최신 트렌드인 절제된 반투명 레이어(Subtle Glass/Blur)를 선택적으로 허용합니다.

## 2. Color Palette & Roles

Color Hunt의 인더스트리얼·네이비·오렌지 인기 팔레트(`#DC5F00 / #373A40 / #686D76 / #EEEEEE`, `#233D4D / #FE7F2D / #EAECF0`, `#25343F / #BFC9D1 / #EAEFEF / #FF9B51`)를 실전 프로덕트 접근성 기준에 맞게 재정비했습니다.

- **6 : 3 : 1 황금 비율:**
  - **60% (`background`):** 스테이션 화이트(`#FFFFFF`) / 다크 관제실 차콜(`#14191D`)
  - **30% (`surface`):** 레일 티타늄 그레이(`#EAEFEF`) / 다크 스틸(`#1D242A`)
  - **10% (`primary` + `accent`):** 딥 레일 슬레이트(`#233D4D`)를 구조적 핵심 액션에 사용하고, **시그널 오렌지(`#DC5F00`, 다크 `#FF9B51`)**는 최우선 강조·활성 인디케이터·주요 수치 포인트에만 절제해서 사용합니다.
- **철도 신호기 시맨틱 (Material Design + Wayfinding):**
  - 모든 상태 컬러는 철도 신호 체계(`진행 #1B7F5C` / `주의 #D9820B` / `정지 #C93B3B` / `안내 #3D637A`)로 통일하며, hex 값이 아닌 시맨틱 역할 이름으로 적용합니다.
- **다크 모드 규칙:**
  - 순수 블랙(`#000000`)을 배경으로 쓰지 않습니다. `primary(#233D4D)`를 미세하게 섞은 야간 관제실 톤(`#14191D` → `#1D242A` → `#25343F`)으로 고도가 높아질수록 표면 명도를 단계적으로 밝힙니다.
- **접근성 (WCAG 2.1 AA 필수):**
  - 일반 텍스트는 배경과 최소 **4.5:1**, 큰 텍스트(18px Bold 이상) 및 UI 컴포넌트는 최소 **3:1**의 명도 대비를 유지합니다.
  - 시그널 오렌지 버튼에 흰색 텍스트를 쓸 경우 대비 확보를 위해 `accent-hover(#C25100)`를 사용하거나, 다크 텍스트 조합을 검토합니다.
- **그라데이션 금지:** 장식용 그라데이션은 금지합니다. 아이콘과 그래픽은 라이트/다크 모드 양쪽에서 모두 잘 보이도록 중간 명도를 우선 사용합니다.

## 3. Typography Rules

- **서체 체계:**
  - **본문/UI:** 한국어 가독성이 뛰어난 **Pretendard** 최우선 (대체: Noto Sans KR / Spoqa Han Sans).
  - **공학·철도 데이터 (`font-family-mono`):** 시간표, 노선/열차 번호, 버전, 좌표, 상태 코드, 단축키 배지 등 정밀한 정보에는 **JetBrains Mono**를 조합해 공대·철도 특유의 정돈된 인상을 만듭니다.
- **위계와 리듬:**
  - 제목(Display ~ H2)은 `line-height: 1.3~1.4`와 음수 자간(`-0.015em ~ -0.025em`)으로 밀도 있게 조입니다.
  - 본문(`body-sm` ~ `body-lg`, 14–17px)은 `line-height: 1.55~1.6`으로 넉넉한 행간을 확보합니다.
  - `12px (label-sm)`은 법적 고지, 각주 등 최하위 보조 정보에만 제한적으로 사용합니다.
- **숫자 정렬 (시간표·계측기 원칙):** 가격, 시간표, 카운터, 데이터 테이블 등 숫자가 변하거나 열을 맞춰야 하는 모든 영역에는 `font-variant-numeric: tabular-nums`를 필수 적용합니다.

## 4. Component Stylings

모든 인터랙티브 컴포넌트는 Material Design 및 Apple HIG 표준에 따라 **Default / Hover / Active(Pressed) / Focus-Visible / Disabled** 5가지 상태를 반드시 정의합니다.

- **Touch Target (공통 접근성):** 클릭·터치 가능한 모든 요소는 최소 **`44px × 44px`** (권장 `48px × 48px`)의 터치 영역을 확보합니다.
- **Buttons:**
  - `Primary`: 화면당 핵심 액션 **1개**에만 사용 (`height: 48~52px`, `radius: 12px`, `primary(#233D4D)` 배경 + `on-primary` 텍스트). 긴급·핵심 전환(예: 예매 확정, 실행)에만 선택적으로 `accent-hover(#C25100)` 허용.
  - `Secondary`: 보조 액션 (`surface(#EAEFEF)` 배경 + `on-surface` 텍스트).
  - `Ghost / Text`: 닫기, 부가 이동용.
- **Cards:**
  - **보더리스(Borderless) 기본:** 테두리 선이나 상단 컬러 바 없이 `background` 위 `surface(#EAEFEF)` 톤 차이로 영역을 구분합니다. (`radius: 16px`, `padding: 20px`)
  - 단, 대시보드·시간표·스펙 시트처럼 데이터 밀도가 높은 공학 UI에 한해 `1px solid border-subtle`의 미세한 헤어라인 구분을 예외적으로 허용합니다.
  - 연관된 정보를 묶을 때만 카드를 사용하며, 단독 정보는 깔끔한 리스트나 평면 그리드로 배치합니다.
- **Status Badges & Route Tags (철도·공대 특화):**
  - 노선 번호, 상태 코드, 스펙 태그는 `radius: 4px (xs)` + `JetBrains Mono (code-sm)`로 간결하게 표시해 과도하게 둥근 '알약(pill) 남발'을 피합니다.
- **Inputs & Forms:**
  - 기본 상태에서 `surface-subtle` 배경 또는 `border-subtle`을 사용하고, 포커스 시 명확한 `2px` 포커스 링(`primary` 또는 `accent`)을 제공합니다.
  - 에러 상태는 색상만으로 알리지 않고, 하단 헬퍼 텍스트(원인 + 해결 방법)를 함께 노출합니다.
- **Navigation & Overlays:**
  - 플로팅 탭바/내비게이션 사용 시 탭 개수는 **2~5개**로 제한하며, `backdrop-filter: blur(16px)` + 반투명 `surface-elevated`를 활용할 수 있습니다.
- **Icons & Graphics:**
  - 화면당 **히어로 그래픽 1개** 원칙. 나머지는 24–40px 크기의 단정하고 기하학적인 선형(Line) 또는 듀오톤 아이콘으로 위계를 낮춥니다.
  - 아이콘과 이모지를 나란히 병렬 배치하지 않으며, 손그림·과도한 만화풍 대신 선명한 디지털·테크니컬 스타일을 유지합니다.

## 5. Layout Principles

- **4px / 8px 스페이싱 그리드 (Material Design):** 모든 마진, 패딩, 간격은 4px의 배수(주로 8, 16, 24, 40px)만 사용합니다. 임의의 픽셀 값(예: `13px`, `22px`) 사용을 금지합니다.
- **섹션 리듬 변화 (Anti-AI-Slop):**
  - 모든 섹션을 동일한 `Eyebrow → Title → Description → Button → 3단 카드` 공식으로 반복하지 않습니다.
  - 텍스트 중심 섹션, 좌우 교차 레이아웃, 철도 시간표형 컴팩트 리스트, 데이터 그리드를 콘텐츠 성격에 맞게 교차 배치해 리듬감을 만듭니다.
- **콘텐츠 유형별 밀도 조절:**
  - **탐색/조회/시간표 화면:** 미니멀한 필터 + 스캔하기 쉬운 컴팩트 리스트 UI (`tabular-nums` 정렬).
  - **에디토리얼/허브 화면:** 히어로 영역 + 큐레이션 카드 그리드.
- **고정 앵커:** 헤더와 푸터의 구조는 모든 서브페이지에서 일관되게 유지합니다.

## 6. Depth & Elevation

- **1원칙 — 톤으로 층위 구분 (Tonal Elevation):** 선(border)이나 무거운 그림자(drop-shadow) 대신 `background` → `surface` → `surface-elevated`의 명도·톤 차이로 계층을 표현합니다.
- **2원칙 — 그림자는 떠 있는 요소에만 제한:**
  - 일반 카드: `shadow: none`
  - 플로팅 버튼(FAB), 드롭다운, 토스트, 모달: 얕고 넓게 퍼지는 소프트 섀도우만 허용 (`0 8px 24px rgba(20, 25, 29, 0.10)` 이하, 오프셋 8px 초과 금지).
- **모션 & 마이크로 인터랙션 (Material + Toss):**
  - 모션은 실제 상태 변화(전환, 피드백, 진행)를 설명할 때만 사용합니다.
  - 로딩이 아닌데 로딩 애니메이션을 넣거나, 의미 없는 파티클/반짝임 효과를 금지합니다.
  - 기본 트랜지션: `150ms ~ 220ms`, `cubic-bezier(0.2, 0, 0, 1)` (기계적이고 정밀하게 반응해 부드럽게 안착). `prefers-reduced-motion` 설정을 존중합니다.

## 7. Do's and Don'ts (UX Writing & Anti-Dark Patterns 포함)

### Visual & Layout
- **DO:** 딥 레일 슬레이트(`#233D4D`)와 레일 티타늄(`#EAEFEF`)으로 차분한 기반을 잡고, 시그널 오렌지(`#DC5F00`)는 10% 이내의 핵심 포인트에만 사용합니다.
- **DO:** 수치·시간·코드·노선 정보에는 `JetBrains Mono`와 `tabular-nums`를 적용해 엔지니어링 정밀도를 살립니다.
- **DO:** 한 화면에 1개의 핵심 CTA와 1개의 히어로 그래픽만 강조합니다.
- **DON'T:** 기본 AI 파란색(`#2563EB`), 보라색 네온 그라데이션, 요청받지 않은 이모지 남발을 금지합니다.
- **DON'T:** 모든 정보를 무조건 3~4단 균일 카드 그리드에 우겨넣지 않습니다.

### Korean UX Writing (Toss 보이스톤 기준)

| 원칙 | 규칙 | 예시 |
| :--- | :--- | :--- |
| **해요체 통일** | 상황과 맥락에 관계없이 모든 UI 문구는 해요체 사용 | 확인하세요 → **확인해요** |
| **능동적 말하기** | 수동형 대신 주체가 명확한 능동형 우선 (종료·만료 등 예외 허용) | 완료됐어요 → **완료했어요** |
| **긍정적 프레이밍** | 막힌 상황도 조건형/해결책 중심으로 안내 | 안 돼요 → **~하면 할 수 있어요** |
| **캐주얼한 경어** | 과도한 높임말(`~시겠어요?`, `께`, `계시다`) 제거 | 계신가요? → **있나요?** |
| **명사 나열 금지** | 딱딱한 한자어 명사 조합을 동사형으로 풀어쓰기 | 본인인증 완료 → **본인을 확인했어요** |
| **명확한 버튼 라벨** | 다이얼로그 왼쪽 버튼은 '취소' 대신 **닫기**, CTA는 다음 행동을 직관적으로 예고 | 확인 → **열차 조회하기** |

### Anti-Dark Patterns (절대 위반 금지 규칙)
1. **진입 인터럽트 금지:** 화면 진입 직후 전면 광고나 푸시 알림 동의 바텀시트를 띄우지 않습니다.
2. **이탈 방해 금지:** 뒤로 가기 동작을 가로막아 잔류를 강요하는 바텀시트를 띄우지 않습니다.
3. **명확한 거절 경로:** 모든 제안·동의 프롬프트에는 동등하게 인지 가능한 거절/닫기 선택지를 제공합니다.
4. **흐름 중 기습 광고 금지:** 사용자가 예상한 액션 경로 중간에 전면 광고를 끼워 넣지 않습니다.
5. **감정 호소 그래픽 금지:** 우는 캐릭터 등으로 이탈에 죄책감을 유발하는 표현을 사용하지 않습니다.

## 8. Responsive Behavior

- **모바일 기준 논리 해상도 설계 (Toss 원칙):** 기기별 픽셀 대응 대신 하나의 논리 해상도(모바일 세로 `360×640 ~ 420×740`)를 기준으로 유연하게 스케일링합니다.
- **표준 브레이크포인트 (Adaptive Layout):**
  - `Mobile`: `< 640px` (단일 컬럼, 하단 고정 CTA 또는 플로팅 탭바)
  - `Tablet`: `640px ~ 1024px` (유연한 2컬럼, 넉넉한 좌우 여백)
  - `Desktop`: `> 1024px` (최대 컨테이너 너비 `1200px` 중앙 정렬, 탐색용 사이드바 또는 상단 내비게이션)
- **Safe Area & 에셋 최적화:**
  - 노치, 카메라 홀, Dynamic Island, 하단 홈 인디케이터 영역은 반드시 CSS `env(safe-area-inset-*)`로 보호합니다.
  - 래스터 이미지는 `1x` + `2x` 구성을 기본으로 하며(아이콘은 SVG 우선), 불필요한 해상도 분기를 만들지 않습니다.

## 9. Agent Prompt Guide

AI 코딩/디자인 에이전트(Cursor, Claude Code, Copilot, Stitch 등)는 이 프로젝트의 UI 코드를 작성하거나 수정할 때 아래 체크리스트를 **반드시** 순서대로 실행해야 합니다.

1. **선행 참조:** 컴포넌트를 생성하기 전 항상 이 `DESIGN.md`의 `tokens`와 1~8번 섹션을 먼저 읽습니다.
2. **토큰 엄수:** 문서에 정의되지 않은 임의의 색상(특히 기본 AI 파란색/보라색), 폰트, 4px 배수가 아닌 간격 값을 하드코딩하지 않습니다. 컬러는 반드시 `primary(#233D4D)`, `accent(#DC5F00)`, `surface(#EAEFEF)` 등 정의된 시맨틱 토큰만 사용합니다.
3. **공대·철도 디테일 확인:** 숫자·시간·코드·배지 영역에 `tabular-nums`와 `JetBrains Mono`, 그리고 `radius.xs(4px)`가 일관되게 적용되었는지 확인합니다.
4. **접근성 자동 검증:** 생성한 모든 텍스트-배경 조합이 WCAG AA(4.5:1)를 충족하는지, 모든 버튼·입력 요소가 `44px` 이상 터치 영역과 `focus-visible` 스타일을 갖췄는지 확인합니다.
5. **상태 및 엣지 케이스 구현:** 정상 상태뿐 아니라 `hover`, `active`, `disabled`, `loading(실제 비동기 시)`, `empty`, `error` 상태를 빠짐없이 설계합니다.
6. **AI 티 제거 및 한국어 검수:** 장식용 그라데이션, 3단 카드 반복, 다크 패턴이 있다면 즉시 제거하고, 모든 한국어 UI 문구를 7번 섹션의 **해요체·능동형·긍정형·명확한 CTA** 규칙에 맞게 다듬습니다.