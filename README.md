# Figma Screen Blueprint

**English** · [한국어](#한국어)

A Claude/Codex-style skill for turning full-screen Figma links into validated implementation blueprints before writing code.

Most Figma-to-code tools convert a single frame and hand you raw React/Tailwind scaffolding. This skill works at the screen level: it plans the **whole screen**, validates that every node it references exists, collects design context and tokens, and produces a **manifest** before any code is written. It is framework-agnostic — web, iOS, Android, desktop, or any other UI stack.

The focus is **planning, validation, and reproducibility** rather than raw code generation. No invented UI, no hardcoded canvas widths, no copy-pasted JSX.

## Two modes

Both modes share the same front half and diverge at the manifest.

- **Document mode** — Stop at the manifest. You get a decomposition document: validated child-node links, layout/token notes, component-reuse candidates, and open questions. No code is written.
  Triggered by: *"create a breakdown / manifest"*, *"document this screen"*, *"review-only"*, *"don't implement yet"*.
- **Implementation mode** — Continue past the manifest: inspect the target codebase, map Figma targets onto its components and tokens, build, then review **target-by-target against Figma** and fix anything that drifted.
  Triggered by: *"implement"*, *"build"*, *"convert to code"*, *"make it like Figma"*.

If you just paste a link with no clear verb, the skill asks which mode you want before proceeding.

## How it works

1. **Parse** the Figma link — file key, node ID, dev flag, and any state label (handling the URL-hyphen ↔ MCP-colon node-id conversion).
2. **Triangulate** three sources and trust none alone: `get_metadata` decides structure, `get_screenshot` resolves visual ambiguity, and `get_design_context` is treated as a reference scaffold — never copied verbatim.
3. **Decompose** the node tree into meaningful UI targets (sections, cards, rows, tabs, states) rather than every low-level text or icon node.
4. **Generate and validate** child-node URLs from node IDs — an invalid node is never implemented.
5. **Produce a manifest**: the ordered, validated list of targets, screen states, repeated components, and intentionally-ignored nodes.
6. *(Implementation mode)* **Map, build, and review** — reuse existing components and tokens, convert Figma fill/hug/fixed sizing correctly, handle multi-state views as one stateful view, add previews, then verify each target back against Figma.

## Why use it instead of calling the Figma MCP directly

Raw `get_design_context` output is React/Tailwind scaffolding meant to be re-mapped and validated — not used as-is. This skill is the **read-direction (Figma → code) planning and verification layer** on top of the official Figma MCP tools. It enforces a few rules the raw tools won't:

- Inspect the node tree before writing any code.
- Decompose into reusable targets; implement repeated rows/cards **once**, rendered from data.
- Never hardcode Figma canvas widths as fixed layout widths — a screen-width element is a fill, not `width: 328px`.
- Never invent UI that isn't in the design.
- Reuse the target codebase's existing components, tokens, routing, and state patterns.

## Requirements

- The **Figma MCP server** must be connected in your session. The skill verifies tool availability first and stops with a clear message if it isn't — without it, this is not the right skill.
- A Figma **frame/screen link** (the remote server needs a frame/layer link; the desktop server also supports the current selection).
- Figma MCP reads are rate-limited, so the skill validates only the nodes it will actually use.

## Relationship to the official Figma skills

This skill handles the **Figma → code** direction and is framework-agnostic. It defers to the official skills where they own the work:

- **Code → Figma** (writing to canvas) is out of scope — use `figma-use` / `figma-generate-design` / `figma-generate-library`.
- **SwiftUI targets** — use this skill for the decomposition and manifest, and follow `figma-swiftui` (if available) for iOS-specific mapping.
- **Linking published components to code** — this skill *consumes* Code Connect mappings but doesn't create them; use `figma-code-connect` for that.

## Installation

Install into Claude Code with [`skills`](https://www.npmjs.com/package/skills):

```bash
npx skills add galsealove/figma-screen-blueprint -s figma-screen-blueprint -a claude-code -g
```

The `-g` flag installs globally (`~/.claude/skills/`); drop it to install into the current project (`.claude/skills/`).

<details>
<summary>Manual install</summary>

Copy the `skills/figma-screen-blueprint` directory into your agent's skills folder:

```
skills/
  figma-screen-blueprint/
    SKILL.md
```

For Claude Code, place it under `~/.claude/skills/` (global) or `.claude/skills/` (per project).

</details>

Once installed, the skill is invoked automatically when you provide a Figma screen link and ask to convert, implement, decompose, or review the UI.

## License

Released under the terms in [LICENSE](LICENSE).

---

# 한국어

[English](#figma-screen-blueprint) · **한국어**

전체 화면 Figma 링크를, 코드를 작성하기 전에 **검증된 구현 청사진(blueprint)** 으로 바꿔주는 Claude/Codex 스타일 스킬입니다.

대부분의 Figma-to-code 도구는 프레임 하나를 변환해 React/Tailwind 스캐폴딩을 그대로 제공합니다. 이 스킬은 화면 단위로 동작합니다. **화면 전체**를 계획하고, 참조하는 모든 노드가 실제로 존재하는지 검증하며, 디자인 컨텍스트와 토큰을 수집한 뒤, 코드를 한 줄이라도 쓰기 전에 **매니페스트(manifest)** 를 만듭니다. 프레임워크에 종속되지 않으며 web, iOS, Android, 데스크톱 등 어떤 UI 스택에도 적용됩니다.

단순한 코드 생성보다 **계획, 검증, 재현성**에 초점을 둡니다. 없는 UI를 지어내지 않고, 캔버스 너비를 그대로 박아넣지 않으며, JSX를 복붙하지 않습니다.

## 두 가지 모드

두 모드는 전반부를 공유하며 매니페스트 지점에서 갈라집니다.

- **문서 모드 (Document mode)** — 매니페스트에서 멈춥니다. 검증된 자식 노드 링크, 레이아웃/토큰 노트, 재사용 후보 컴포넌트, 미해결 질문이 담긴 분해 문서를 받습니다. 코드는 작성하지 않습니다.
  트리거: *"breakdown / manifest 만들어줘"*, *"이 화면 문서로 정리해줘"*, *"검토만"*, *"아직 구현하지 마"*.
- **구현 모드 (Implementation mode)** — 매니페스트 이후로 계속 진행합니다. 대상 코드베이스를 점검하고, Figma 타깃을 그 컴포넌트와 토큰에 매핑한 뒤 빌드하고, **타깃별로 Figma와 대조 리뷰**하여 어긋난 부분을 수정합니다.
  트리거: *"구현해줘"*, *"빌드해줘"*, *"코드로 변환해줘"*, *"Figma처럼 만들어줘"*.

동사 없이 링크만 붙여넣으면, 스킬이 진행 전에 어떤 모드를 원하는지 먼저 물어봅니다.

## 동작 방식

1. **링크 파싱** — file key, 노드 ID, dev 플래그, 상태 라벨을 추출합니다 (URL의 하이픈 ↔ MCP의 콜론 노드 ID 변환 포함).
2. **삼각 검증 (Triangulate)** — 세 출처를 쓰되 어느 하나도 단독으로 믿지 않습니다. `get_metadata`로 구조를 결정하고, `get_screenshot`으로 시각적 모호함을 해소하며, `get_design_context`는 참조용 스캐폴딩으로만 다룹니다(그대로 복사하지 않음).
3. **분해 (Decompose)** — 노드 트리를 모든 저수준 텍스트/아이콘이 아니라 의미 있는 UI 타깃(섹션, 카드, 행, 탭, 상태)으로 분해합니다.
4. **링크 생성 및 검증** — 노드 ID로부터 자식 노드 URL을 만들고 검증합니다. 유효하지 않은 노드는 구현하지 않습니다.
5. **매니페스트 생성** — 순서가 매겨지고 검증된 타깃 목록, 화면 상태, 반복 컴포넌트, 의도적으로 제외한 노드를 정리합니다.
6. *(구현 모드)* **매핑 · 빌드 · 리뷰** — 기존 컴포넌트와 토큰을 재사용하고, Figma의 fill/hug/fixed 사이징을 올바르게 변환하며, 다중 상태 화면을 하나의 상태 기반 뷰로 처리하고, 프리뷰를 추가한 뒤 각 타깃을 다시 Figma와 대조해 검증합니다.

## Figma MCP를 직접 호출하지 않고 이 스킬을 쓰는 이유

가공되지 않은 `get_design_context` 출력은 그대로 쓰라는 것이 아니라 다시 매핑하고 검증해야 할 React/Tailwind 스캐폴딩입니다. 이 스킬은 공식 Figma MCP 도구 위에 얹히는 **읽기 방향(Figma → code) 계획·검증 레이어**입니다. 원본 도구가 강제하지 않는 규칙들을 지킵니다.

- 코드를 쓰기 전에 노드 트리를 먼저 점검합니다.
- 재사용 가능한 타깃으로 분해하고, 반복되는 행/카드는 데이터로부터 렌더링하도록 **한 번만** 구현합니다.
- Figma 캔버스 너비를 고정 레이아웃 너비로 박아넣지 않습니다 — 화면 너비 요소는 `width: 328px`가 아니라 fill입니다.
- 디자인에 없는 UI를 지어내지 않습니다.
- 대상 코드베이스의 기존 컴포넌트, 토큰, 라우팅, 상태 패턴을 재사용합니다.

## 요구 사항

- 세션에 **Figma MCP 서버**가 연결되어 있어야 합니다. 스킬은 먼저 도구 가용성을 확인하고, 없으면 명확한 메시지와 함께 중단합니다 — 연결이 없으면 이 스킬은 맞지 않습니다.
- Figma **프레임/화면 링크** (원격 서버는 프레임/레이어 링크가 필요하고, 데스크톱 서버는 현재 선택 영역도 지원합니다).
- Figma MCP 읽기는 rate-limit이 있으므로, 스킬은 실제로 사용할 노드만 검증합니다.

## 공식 Figma 스킬과의 관계

이 스킬은 **Figma → code** 방향을 담당하며 프레임워크에 종속되지 않습니다. 각 영역을 담당하는 공식 스킬에는 위임합니다.

- **Code → Figma** (캔버스에 쓰기)는 범위 밖입니다 — `figma-use` / `figma-generate-design` / `figma-generate-library`를 사용하세요.
- **SwiftUI 타깃** — 분해와 매니페스트에는 이 스킬을 쓰고, iOS 특화 매핑은 `figma-swiftui`(가능한 경우)를 따르세요.
- **퍼블리시된 컴포넌트와 코드 연결** — 이 스킬은 Code Connect 매핑을 *소비*할 뿐 생성하지는 않습니다. 생성은 `figma-code-connect`를 사용하세요.

## 설치

[`skills`](https://www.npmjs.com/package/skills)로 Claude Code에 설치합니다.

```bash
npx skills add galsealove/figma-screen-blueprint -s figma-screen-blueprint -a claude-code -g
```

`-g` 플래그는 전역(`~/.claude/skills/`)에 설치합니다. 빼면 현재 프로젝트(`.claude/skills/`)에 설치됩니다.

<details>
<summary>수동 설치</summary>

`skills/figma-screen-blueprint` 디렉터리를 에이전트의 skills 폴더로 복사합니다.

```
skills/
  figma-screen-blueprint/
    SKILL.md
```

Claude Code의 경우 `~/.claude/skills/`(전역) 또는 `.claude/skills/`(프로젝트별)에 두세요.

</details>

설치 후에는 Figma 화면 링크를 제공하고 UI를 변환·구현·분해·리뷰해 달라고 요청하면 스킬이 자동으로 호출됩니다.

## 라이선스

[LICENSE](LICENSE)의 조건에 따라 배포됩니다.
