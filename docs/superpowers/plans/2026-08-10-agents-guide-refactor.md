# AgentTool AGENTS Guide Refactor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `AGENTS.md`를 150~200줄의 불변 규칙 인덱스로 축소하고 상세 AI 작업 절차를 `docs/contributing/AI_AGENT_WORKFLOW.md`로 분리한다.

**Architecture:** `AGENTS.md`는 항상 읽어야 하는 핵심 규칙과 책임 문서 routing만 소유한다. 변경 유형별 순차 절차와 완료 checklist는 contributor workflow 문서가 소유하며, 제품·아키텍처·규격·기술·저장소 상세 설명은 기존 책임 문서를 참조한다.

**Tech Stack:** Markdown, Git, ripgrep, POSIX shell utilities

## Global Constraints

- `AGENTS.md`는 150~200줄을 목표로 하고 220줄을 넘지 않는다.
- Public Contract, 제품 방향, 플랫폼 전략과 개발 우선순위의 의미를 변경하지 않는다.
- `AGENTS.md`는 프로젝트 정의, 불변 원칙, source-of-truth routing, 변경 규칙, safety gate와 완료 조건만 소유한다.
- `docs/contributing/AI_AGENT_WORKFLOW.md`는 작업 전 확인, 변경 유형별 workflow, validation과 completion checklist만 소유한다.
- Tool-first, shared domain logic, Specification-first, Provider isolation, On-device first와 Flutter native wrapper 원칙을 보존한다.
- Validation → Policy/Permission → Confirmation → Execution gate를 보존한다.
- 기존 Coding Principles 10개의 의미를 모두 보존한다.
- 상세 제품·아키텍처·규격·기술·저장소 설명을 두 가이드 문서에 복제하지 않는다.
- 로컬 Markdown 링크는 현재 존재하는 책임 문서만 가리킨다.
- 변경은 `AGENTS.md`, `docs/contributing/AI_AGENT_WORKFLOW.md`, 이 작업의 설계·계획 문서로 제한한다.

---

### Task 1: AI Agent Workflow 분리

**Files:**
- Create: `docs/contributing/AI_AGENT_WORKFLOW.md`
- Reference: `docs/superpowers/specs/2026-08-10-agents-guide-refactor-design.md`
- Reference: `docs/PROJECT_STRUCTURE.md`

**Interfaces:**
- Consumes: 설계 문서의 Move 분류와 기존 `AGENTS.md`의 AI Coding Agent Instructions
- Produces: Task 2의 `AGENTS.md`가 링크할 상세 변경 workflow

- [ ] **Step 1: 생성 전 상태를 확인한다**

Run:

```bash
test ! -e docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: exit 0. 동일 경로에 기존 사용자 문서가 없어야 한다.

- [ ] **Step 2: 문서 책임과 적용 우선순위를 작성한다**

문서 첫 부분에 다음 의미를 명시한다.

```text
Purpose: AI coding agent의 변경 실행 절차
Authority: AGENTS.md의 불변 규칙을 구체화하며 재정의하지 않음
Conflict precedence: SPECIFICATION > platform implementation,
PROJECT_STRUCTURE > ad-hoc repository layout, PRD > inferred product scope
```

- [ ] **Step 3: 작업 시작 workflow를 작성한다**

다음 순서를 checklist로 제공한다.

```text
1. AGENTS.md
2. 관련 docs 책임 문서
3. 관련 spec 문서·schema·example
4. 대상 SDK 또는 platform bridge
5. 관련 tests/conformance/fixtures
6. Git status와 기존 사용자 변경 확인
```

아직 존재하지 않는 `spec/` 또는 SDK는 존재한다고 가정하지 말고 목표 구조임을 명시한다.

- [ ] **Step 4: 변경 유형별 workflow를 작성한다**

다음 heading과 순서를 사용한다.

```text
Specification Changes
Platform SDK Changes
Provider Adapter Changes
Flutter Wrapper Changes
Documentation-Only Changes
```

Specification 변경 순서는 `spec docs/schema/example → conformance cases → native/web SDK → Flutter wrapper → examples`로 명시한다. Provider 변경은 adapter 경계, availability, error mapping과 public type leakage 검사를 포함한다. Flutter 변경은 독립 runtime을 만들지 않고 Dart handler의 양방향 bridge semantic을 확인한다.

- [ ] **Step 5: 검증과 완료 checklist를 작성한다**

다음을 포함한다.

```text
- model output input/schema validation
- policy, permission, confirmation gates
- application business validation
- common error semantic
- provider type/import isolation
- cross-platform representability
- deterministic core/runtime tests without real on-device model
- conformance status: pass/fail/planned를 구분하고 미지원 기능을 pass 처리하지 않음
- docs/examples/current-status accuracy
- git diff scope and user-change preservation
```

- [ ] **Step 6: workflow 문서를 검증한다**

Run:

```bash
rg -n '^## (Before Starting|Specification Changes|Platform SDK Changes|Provider Adapter Changes|Flutter Wrapper Changes|Documentation-Only Changes|Validation|Completion Checklist)$' docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: 8개 heading이 각각 한 번 나타난다.

Run:

```bash
rg -n 'UI Automation|Specification|Provider|On-device|Flutter|Confirmation|conformance|Git status' docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: workflow에 필요한 경계 및 검증 용어가 존재한다.

Run:

```bash
git diff --check -- docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: 출력 없이 exit 0.

- [ ] **Step 7: workflow 분리를 커밋한다**

```bash
git add docs/contributing/AI_AGENT_WORKFLOW.md
git commit -m "docs: add AI agent contribution workflow"
```

### Task 2: AGENTS.md를 불변 규칙 인덱스로 축소

**Files:**
- Modify: `AGENTS.md`
- Reference: `docs/contributing/AI_AGENT_WORKFLOW.md`
- Reference: `docs/PRD.md`
- Reference: `docs/ARCHITECTURE.md`
- Reference: `docs/SPECIFICATION.md`
- Reference: `docs/TECH_STACK.md`
- Reference: `docs/PROJECT_STRUCTURE.md`

**Interfaces:**
- Consumes: Task 1의 workflow 링크와 설계 문서의 Keep/Replace 분류
- Produces: 모든 AI coding agent가 항상 읽는 150~200줄 규칙 인덱스

- [ ] **Step 1: 기존 문서가 목표를 위반함을 확인한다**

Run:

```bash
test "$(wc -l < AGENTS.md)" -gt 220
```

Expected: exit 0. 기존 문서는 220줄을 초과한다.

- [ ] **Step 2: AGENTS.md를 지정된 section 구조로 다시 작성한다**

다음 top-level heading만 사용한다.

```text
# AgentTool
## Project Definition
## Non-Negotiable Principles
## Source of Truth
## Required Reading Order
## Change Rules
## Cross-Platform Public Concept Check
## Safety and Execution Gates
## Forbidden Dependencies and Patterns
## Completion Requirements
## Detailed Workflow
```

- [ ] **Step 3: 불변 원칙을 보존한다**

`Non-Negotiable Principles`에 다음 의미를 각각 독립 규칙으로 포함한다.

```text
Tool-first, not UI automation
Explicit tool registration
Shared application domain logic
Specification-first
Provider-independent public API
On-device first with application-controlled fallback
Untrusted model output
Application-owned final business validation
Safety by default
Small SDK integration surface
Native Android/iOS SDKs and Flutter native wrapper
MCP-aware but not MCP-dependent
```

- [ ] **Step 4: 책임 문서 routing과 변경 규칙을 작성한다**

`Source of Truth`에서 각 파일의 책임을 한 줄로 정의하고 실제 Markdown link를 사용한다.

```text
PRD → product scope
ARCHITECTURE → runtime layers/data flow
SPECIFICATION → normative semantics
TECH_STACK → technology decisions/deferred choices
PROJECT_STRUCTURE → repository/dependency boundaries
AI_AGENT_WORKFLOW → operational procedure
```

규격 충돌을 조용히 구현 쪽에 맞추지 않으며, 변경 이유와 cross-platform 영향을 먼저 명시하도록 한다.

- [ ] **Step 5: Public Concept 및 safety checklist를 작성한다**

Public Concept은 Android, iOS, Flutter bridge, Web, JSON serialization에서 표현 가능하고 Provider-neutral하며 MCP와 불필요하게 충돌하지 않아야 한다.

Tool execution order는 다음과 같이 작성한다.

```text
registry lookup → argument parse → input schema validation → policy and
permission evaluation → required confirmation → executor → application
business validation → optional output validation → ToolResult
```

실패한 gate 이후 executor를 호출하지 않는다는 규칙을 명시한다.

- [ ] **Step 6: 금지 규칙과 완료 조건을 작성한다**

다음을 금지한다.

```text
SDK 간 직접 의존
core/runtime의 concrete provider 의존
Public API의 provider type/error leakage
Flutter의 독립 agent runtime/provider client
Web core의 DOM automation
production code의 examples/conformance/tooling 의존
등록되지 않은 Tool 실행과 validation/confirmation 우회
```

완료 조건은 관련 tests, conformance, docs/status, dependency boundary, diff scope와 사용자 변경 보존을 포함한다.

- [ ] **Step 7: 길이와 구조를 검증한다**

Run:

```bash
lines=$(wc -l < AGENTS.md); test "$lines" -ge 150; test "$lines" -le 200; printf 'AGENTS.md lines=%s\n' "$lines"
```

Expected: exit 0, line count 150~200.

Run:

```bash
rg -n '^## ' AGENTS.md
```

Expected: 지정된 10개 `##` section이 각각 한 번 나타난다.

- [ ] **Step 8: 핵심 원칙과 링크를 검증한다**

Run:

```bash
rg -ni 'tool-first|UI Automation|Domain Logic|Specification-first|Provider|On-device|Flutter|MCP|Confirmation|Business Validation' AGENTS.md
```

Expected: 모든 핵심 원칙이 최소 한 번 나타난다.

Run:

```bash
test -f docs/PRD.md && test -f docs/ARCHITECTURE.md && test -f docs/SPECIFICATION.md && test -f docs/TECH_STACK.md && test -f docs/PROJECT_STRUCTURE.md && test -f docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: exit 0.

Run:

```bash
git diff --check -- AGENTS.md
```

Expected: 출력 없이 exit 0.

- [ ] **Step 9: AGENTS 인덱스 축소를 커밋한다**

```bash
git add AGENTS.md
git commit -m "docs: reduce AGENTS to core rules"
```

### Task 3: 의미 보존 및 중복 교차 검증

**Files:**
- Verify: `AGENTS.md`
- Verify: `docs/contributing/AI_AGENT_WORKFLOW.md`
- Verify: `docs/superpowers/specs/2026-08-10-agents-guide-refactor-design.md`
- Verify: `docs/superpowers/plans/2026-08-10-agents-guide-refactor.md`

**Interfaces:**
- Consumes: Task 1 workflow와 Task 2 규칙 인덱스
- Produces: line-count, meaning preservation, links, duplication, scope 검증 증거

- [ ] **Step 1: Coding Principles 의미 보존 matrix를 작성한다**

`docs/superpowers/reports/2026-08-10-agents-guide-refactor-verification.md`를 생성하고 기존 10개 원칙 각각에 대해 새 `AGENTS.md`의 heading과 규칙을 매핑한다. 각 row는 `Original principle`, `New location`, `Preserved meaning` 열을 가지며 모든 row의 마지막 값은 `yes`여야 한다.

- [ ] **Step 2: line count와 heading을 재검증한다**

Run:

```bash
lines=$(wc -l < AGENTS.md); test "$lines" -ge 150; test "$lines" -le 200; test "$(rg -c '^## ' AGENTS.md)" -eq 10
```

Expected: exit 0.

- [ ] **Step 3: 중복과 책임 침범을 검토한다**

두 가이드 문서에서 3줄 이상의 동일 문단, 긴 TMS 예제, 플랫폼 기술 선택의 상세 설명, 전체 repository tree가 남아 있지 않은지 확인한다. 발견 시 책임 문서 링크와 한 줄 규칙으로 교체한다.

Run:

```bash
rg -n '평택|부산|create_dispatch\(|agent-tool/|Apple Foundation Models adapter|Gemini Nano Adapter' AGENTS.md docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: 긴 demo/implementation 설명 결과가 없다. 핵심 원칙 문맥에서 Provider 이름이 필요한 경우 verification report에 이유를 기록한다.

- [ ] **Step 4: 링크와 placeholder를 검증한다**

Run:

```bash
test -f docs/PRD.md && test -f docs/ARCHITECTURE.md && test -f docs/SPECIFICATION.md && test -f docs/TECH_STACK.md && test -f docs/PROJECT_STRUCTURE.md && test -f docs/contributing/AI_AGENT_WORKFLOW.md
```

Expected: exit 0.

Run:

```bash
rg -n 'TBD|TODO|FIXME|XXX|\]\(\)' AGENTS.md docs/contributing/AI_AGENT_WORKFLOW.md docs/superpowers/reports/2026-08-10-agents-guide-refactor-verification.md
```

Expected: 출력 없이 `rg` exit 1.

- [ ] **Step 5: whitespace와 변경 범위를 검증한다**

Run:

```bash
git diff --check origin/main..HEAD
git diff --name-only origin/main..HEAD
```

Expected: whitespace 오류가 없고 변경 파일은 `AGENTS.md`, workflow 문서, 이 작업의 spec/plan/report뿐이다.

- [ ] **Step 6: verification report를 커밋한다**

```bash
git add docs/superpowers/reports/2026-08-10-agents-guide-refactor-verification.md
git commit -m "docs: verify AGENTS guidance coverage"
```
