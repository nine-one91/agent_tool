# AgentTool Document Consistency Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 기존 AgentTool 문서의 공통 계약과 목표 저장소 구조를 `SPECIFICATION.md` 및 `PROJECT_STRUCTURE.md` 기준으로 일관되게 정리한다.

**Architecture:** 규범적 계약은 `SPECIFICATION.md`, 저장소 경계는 `PROJECT_STRUCTURE.md`가 소유한다. 다른 문서는 각자의 제품·아키텍처·기술 선택 책임을 유지하면서 충돌하는 표현만 표적으로 수정한다.

**Tech Stack:** Markdown, Git, ripgrep

## Global Constraints

- Tool 필수 필드는 `name`, `description`, `inputSchema`다.
- Tool 선택 필드는 `outputSchema`, `policy`, `metadata`다.
- `executor`는 직렬화되는 Tool Definition이 아니라 Runtime 등록 정보다.
- JSON property는 `camelCase`, Tool name과 직렬화 enum value는 `snake_case`를 사용한다.
- `ConfirmationRequest.id`를 `ConfirmationResult.confirmationId`가 참조한다.
- Output Schema Validation은 `outputSchema`가 존재할 때만 수행한다.
- 목표 저장소 구조는 `spec/docs`, `spec/schemas`, `spec/examples`를 사용한다.
- SDK, JSON Schema, CI, conformance fixture 또는 플랫폼 scaffold를 만들지 않는다.
- Provider 및 PoC 의존 결정은 확정하지 않는다.

---

### Task 1: 규범적 계약 정리

**Files:**
- Modify: `docs/SPECIFICATION.md:269`
- Modify: `docs/SPECIFICATION.md:862`
- Modify: `docs/SPECIFICATION.md:959`
- Modify: `docs/SPECIFICATION.md:1719`
- Modify: `docs/ARCHITECTURE.md:122`
- Modify: `docs/ARCHITECTURE.md:617`
- Modify: `docs/ARCHITECTURE.md:658`
- Modify: `docs/ARCHITECTURE.md:832`

**Interfaces:**
- Consumes: 승인된 설계의 Tool, Confirmation, Session, Output Validation 계약
- Produces: 다른 제품·기술 문서가 참조할 단일 용어와 lifecycle

- [ ] **Step 1: 현재 충돌 표현을 기록한다**

Run:

```bash
rg -n 'Output Schema Validation|Output Validation|confirmationId|"id": "confirm|waitingFor|waiting_for|createDispatch|create_dispatch' docs/SPECIFICATION.md docs/ARCHITECTURE.md
```

Expected: 조건부 Output Validation이 확정되지 않은 표현, 서로 다른 Session enum 표기, Web의 `createDispatch`, Confirmation 식별자 표현이 출력된다.

- [ ] **Step 2: Specification의 Output Validation 계약을 확정한다**

`docs/SPECIFICATION.md`에서 다음 의미를 명시한다.

```text
outputSchema 없음 → Output Schema Validation 생략
outputSchema 있음 → 성공 content를 Model에 반환하기 전에 검증
검증 실패 → 성공 결과로 전달하지 않고 AgentTool 오류로 정규화
```

Open Questions에서 `Tool outputSchema를 필수화할 것인가?`는 유지하되, Validation 수행 조건에 관한 질문은 남기지 않는다. MVP의 `Output Schema → Optional` 표현은 유지한다.

- [ ] **Step 3: Confirmation 식별 관계를 명확히 한다**

`ConfirmationRequest` 예제는 다음 필드를 사용한다.

```json
{
  "id": "confirm_001",
  "toolCallId": "call_001"
}
```

`ConfirmationResult.confirmationId`가 Request의 `id`를 참조한다는 문장을 추가한다. Architecture 예제의 Request 필드도 `id`로 맞춘다.

- [ ] **Step 4: Session enum과 Tool name을 정규화한다**

Architecture의 Session 상태를 다음 값으로 변경한다.

```text
idle
running
waiting_for_tool
waiting_for_confirmation
completed
failed
cancelled
```

Web 예제의 Tool name은 `create_dispatch`로 변경한다. Dart/Swift/Kotlin 함수 이름 예제는 언어 식별자이므로 camelCase를 유지할 수 있다.

- [ ] **Step 5: 조건부 lifecycle을 Architecture에 반영한다**

Tool Call lifecycle의 `Output Validation` 단계를 `Output Validation (if outputSchema exists)`로 바꾸고, 성공 결과에만 적용된다는 설명을 추가한다.

- [ ] **Step 6: Task 1 검증을 실행한다**

Run:

```bash
rg -n 'waitingForTool|waitingForConfirmation|name: "createDispatch"' docs/SPECIFICATION.md docs/ARCHITECTURE.md
```

Expected: 결과가 없다.

Run:

```bash
rg -n -B 3 -A 6 'confirmationId' docs/SPECIFICATION.md docs/ARCHITECTURE.md
```

Expected: `confirmationId`가 `ConfirmationResult` 또는 Request ID 참조 설명에서만 나타나고 `ConfirmationRequest` 자체 필드로는 나타나지 않는다.

Run:

```bash
git diff --check -- docs/SPECIFICATION.md docs/ARCHITECTURE.md
```

Expected: 출력 없이 exit 0.

- [ ] **Step 7: 규범적 계약 변경을 커밋한다**

```bash
git add docs/SPECIFICATION.md docs/ARCHITECTURE.md
git commit -m "docs: normalize runtime contracts"
```

### Task 2: 제품·기술·구조 문서 정렬

**Files:**
- Modify: `docs/PRD.md:448`
- Modify: `docs/PRD.md:1349`
- Modify: `docs/TECH_STACK.md:58`
- Modify: `docs/PROJECT_STRUCTURE.md:87`
- Inspect and modify only on direct conflict: `AGENTS.md`

**Interfaces:**
- Consumes: Task 1에서 정규화한 Tool Definition과 `PROJECT_STRUCTURE.md`의 목표 모노레포 경계
- Produces: 제품 및 기술 문서에서 동일하게 설명되는 계약과 목표 트리

- [ ] **Step 1: Tool 필드 설명을 PRD에서 정규화한다**

PRD의 Tool 설명을 다음 두 그룹으로 나눈다.

```text
필수: name, description, inputSchema
선택: outputSchema, policy, metadata
Runtime registration: executor
```

Executor가 JSON Tool Definition에 포함되지 않는다는 문장을 추가한다.

- [ ] **Step 2: 목표 저장소 트리를 표준 구조로 맞춘다**

PRD와 TECH_STACK의 트리를 다음 최상위 경계로 맞춘다.

```text
docs/
spec/
sdk/
conformance/
examples/
scripts/
tooling/
```

TECH_STACK의 루트 `schemas/`, `fixtures/`, `android/`, `ios/`, `flutter/`, `web/` 구조를 제거하고 `PROJECT_STRUCTURE.md`가 정의한 `spec/`, `sdk/`, `conformance/` 구조를 사용한다.

- [ ] **Step 3: 현재 상태와 목표 구조를 구분한다**

`PROJECT_STRUCTURE.md`의 Repository Layout 앞 설명에 다음 의미를 명확히 남긴다.

```text
아래 트리는 목표 구조이며 현재 존재하는 파일 목록이 아니다.
현재 구현 상태는 Git tree와 각 플랫폼 README/compatibility metadata로 확인한다.
```

PRD와 Architecture의 구조 예제에도 `목표 구조`라는 표현을 사용한다. 아직 없는 문서를 현재 제공되는 문서처럼 표현하지 않는다.

- [ ] **Step 4: AGENTS.md의 직접 충돌 여부만 확인한다**

Run:

```bash
rg -n 'outputSchema|confirmationId|waitingFor|waiting_for|schemas/|sdk/' AGENTS.md
```

Expected: 핵심 원칙과 목표 `spec/schemas`, `sdk/*` 구조만 존재한다. 승인된 계약과 직접 충돌할 때만 해당 문장을 최소 수정한다.

- [ ] **Step 5: Task 2 검증을 실행한다**

Run:

```bash
awk '
  /^```text$/ { in_text = 1; root = 0; next }
  in_text && /^```$/ { in_text = 0; root = 0; next }
  in_text && /^agent-tool\/$/ { root = 1; next }
  root && /^├── (schemas|android|ios|flutter|web)\// { print FILENAME ":" FNR ":" $0; found = 1 }
  END { exit (found ? 1 : 0) }
' docs/*.md
```

Expected: 목표 `agent-tool/` 트리에서 오래된 루트 구조 결과가 없고 exit 0이다. `spec/schemas/` 같은 중첩 경로는 검사 대상이 아니다.

Run:

```bash
git diff --check -- AGENTS.md docs/PRD.md docs/TECH_STACK.md docs/PROJECT_STRUCTURE.md
```

Expected: 출력 없이 exit 0.

- [ ] **Step 6: 제품·기술·구조 문서 변경을 커밋한다**

```bash
git add docs/PRD.md docs/TECH_STACK.md docs/PROJECT_STRUCTURE.md
git add AGENTS.md  # 직접 충돌을 수정한 경우에만
git commit -m "docs: align repository terminology"
```

### Task 3: 전체 문서 교차 검증

**Files:**
- Verify: `AGENTS.md`
- Verify: `docs/PRD.md`
- Verify: `docs/ARCHITECTURE.md`
- Verify: `docs/SPECIFICATION.md`
- Verify: `docs/TECH_STACK.md`
- Verify: `docs/PROJECT_STRUCTURE.md`

**Interfaces:**
- Consumes: Task 1과 Task 2의 정규화된 문서
- Produces: 문서 정합성 완료 증거

- [ ] **Step 1: 금지된 이전 표현을 검색한다**

Run:

```bash
rg -n 'waitingForTool|waitingForConfirmation|name: "createDispatch"' AGENTS.md docs/*.md
awk '
  /^```text$/ { in_text = 1; root = 0; next }
  in_text && /^```$/ { in_text = 0; root = 0; next }
  in_text && /^agent-tool\/$/ { root = 1; next }
  root && /^├── schemas\// { print FILENAME ":" FNR ":" $0; found = 1 }
  END { exit (found ? 1 : 0) }
' docs/*.md
```

Expected: 금지된 camelCase 표현과 목표 `agent-tool/` 트리의 루트 `schemas/` 결과가 없고, 중첩된 `spec/schemas/`는 허용된다.

- [ ] **Step 2: 승인된 계약 표현이 존재하는지 확인한다**

Run:

```bash
rg -n 'waiting_for_tool|waiting_for_confirmation|outputSchema|confirmationId|spec/schemas' AGENTS.md docs/*.md
```

Expected: 각 개념이 책임 문서와 관련 예제에 존재한다.

- [ ] **Step 3: placeholder와 Markdown 오류를 확인한다**

Run:

```bash
rg -n 'TBD|TODO|FIXME|XXX' AGENTS.md docs/*.md
git diff --check
```

Expected: 의도적인 검증 명령 예시 외 placeholder가 없고 `git diff --check`가 출력 없이 exit 0이다.

- [ ] **Step 4: 변경 범위를 확인한다**

Run:

```bash
git status --short
git diff --stat HEAD~2..HEAD
```

Expected: 문서 파일만 변경되며 SDK, schema, CI, conformance 또는 플랫폼 scaffold가 없다.

- [ ] **Step 5: 최종 문서 검증 결과를 커밋할 필요가 있는지 확인한다**

검증 과정에서 추가 수정이 없으면 커밋하지 않는다. 수정이 필요했다면 관련 파일만 stage하고 다음 커밋을 만든다.

```bash
git commit -m "docs: fix consistency review findings"
```
