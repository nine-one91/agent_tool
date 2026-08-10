# AgentTool AGENTS Guide Refactor Design

> Date: 2026-08-10
> Status: Approved for planning
> Scope: AI coding-agent guidance documentation

## 1. Purpose

`AGENTS.md`를 프로젝트의 중복 설명서가 아니라 AI coding agent가 항상 읽어야 하는 짧은 규칙 인덱스로 재구성한다. 제품·아키텍처·규격·기술·저장소 구조의 상세 설명은 기존 책임 문서로 연결하고, 실행 절차와 체크리스트는 별도 contributor 문서로 분리한다.

Public Contract, 제품 방향, 플랫폼 전략 또는 개발 우선순위의 의미는 변경하지 않는다.

## 2. Target Structure

### `AGENTS.md`

목표 길이는 150~200줄이며 220줄을 넘지 않는다. 다음 내용만 유지한다.

1. 한 문단의 프로젝트 정의
2. 변경할 수 없는 핵심 원칙
3. Source of Truth와 문서 읽기 순서
4. 변경 규칙과 금지 의존성
5. 새로운 Public Concept의 cross-platform 검토 항목
6. Safety 및 실행 gate
7. 작업 완료 조건
8. 상세 workflow 문서 링크

### `docs/contributing/AI_AGENT_WORKFLOW.md`

AI coding agent가 실제 변경 작업에서 따라야 하는 순차 절차를 소유한다.

1. 작업 시작 전 확인
2. Specification 변경 workflow
3. Platform SDK 변경 workflow
4. Provider isolation checklist
5. Flutter wrapper checklist
6. Validation 및 conformance
7. 문서와 구현 충돌 처리
8. 작업 완료 checklist

## 3. Content Classification

### Keep in `AGENTS.md`

- UI Automation이 아니라 명시적으로 등록된 Tool을 실행한다.
- UI와 Agent는 동일한 Application Domain Logic을 사용한다.
- Specification이 플랫폼 구현보다 우선한다.
- Provider-specific 타입과 오류를 Public API에 노출하지 않는다.
- On-device를 우선하되 Application 동의 없는 Cloud fallback을 금지한다.
- Tool 실행 전 validation, policy, permission 및 confirmation gate를 적용한다.
- Model output을 신뢰하지 않으며 최종 business validation은 Application이 담당한다.
- Flutter는 Android/iOS native SDK wrapper이며 독립 runtime을 다시 구현하지 않는다.
- Android, iOS, Flutter bridge, Web, JSON Schema에서 표현 가능한 Public Concept만 core에 추가한다.
- SDK 간 직접 의존, provider leakage, UI automation core 도입을 금지한다.

### Move to `AI_AGENT_WORKFLOW.md`

- 작업 전 문서 확인 순서
- Specification 변경의 문서 → schema → conformance → SDK 반영 순서
- Platform SDK와 Provider adapter 변경 절차
- Flutter native/Dart bridge 검토 항목
- 검증 명령 선택과 구현 상태 보고 방식
- Specification과 구현 충돌 시 처리 절차
- 완료 전 diff, test, conformance, documentation 점검

### Replace with Links

- Product Vision, Target User, Non-goals, Core Concepts, Demo, Roadmap, Current Status → `docs/PRD.md`
- Runtime components, lifecycle, Context, Observability, Error architecture → `docs/ARCHITECTURE.md`
- Tool, Context, ToolCall, ToolResult, Policy, Confirmation, Session, Event, Error semantics → `docs/SPECIFICATION.md`
- Platform technology and deferred provider decisions → `docs/TECH_STACK.md`
- Repository tree, module responsibilities, dependency rules, staging → `docs/PROJECT_STRUCTURE.md`

긴 예제, 다이어그램과 동일 개념의 반복 설명은 `AGENTS.md`에서 삭제한다. 링크 대상 문서에 없는 핵심 규칙은 삭제하지 않고 짧은 문장으로 유지하거나 workflow 문서로 옮긴다.

## 4. Document Responsibilities

| Document | Responsibility |
| --- | --- |
| `AGENTS.md` | 모든 AI coding agent에게 항상 적용되는 불변 규칙과 routing |
| `docs/contributing/AI_AGENT_WORKFLOW.md` | 변경 유형별 실행 절차와 완료 checklist |
| `docs/PRD.md` | 제품 목적, 사용자, 범위, MVP 및 roadmap |
| `docs/ARCHITECTURE.md` | Runtime 계층, 구성 요소와 데이터 흐름 |
| `docs/SPECIFICATION.md` | 플랫폼 독립적 normative semantic |
| `docs/TECH_STACK.md` | 기술 선택, 상태와 보류 결정 |
| `docs/PROJECT_STRUCTURE.md` | 목표 저장소 구조와 의존성 경계 |

`AGENTS.md`와 workflow 문서는 위 책임 문서의 내용을 재정의하지 않는다. 링크된 문서와 충돌하면 normative semantic은 `SPECIFICATION.md`, 저장소 경계는 `PROJECT_STRUCTURE.md`, 제품 범위는 `PRD.md`가 우선한다.

## 5. Required Rules Coverage

기존 `AGENTS.md`의 Coding Principles는 다음 상위 규칙으로 모두 보존한다.

1. Provider API 비노출 → Provider isolation
2. Specification 우선 → Specification-first
3. UI Automation 금지 → Tool-first
4. 기존 Domain Logic 재사용 → Shared domain logic
5. 실행 전 Input Validation → Execution gate
6. 위험한 Side Effect Confirmation → Safety gate
7. Model output 불신 → Untrusted model output
8. 최종 Business Validation → Application responsibility
9. On-device 우선과 fallback 선택권 → Explicit model routing
10. SDK 도입 코드 최소화 → Small public API and integration surface

기존 AI Coding Agent Instructions의 문서 읽기 순서, 충돌 보고, platform compatibility 질문은 `AGENTS.md`와 workflow 문서에 분담해 보존한다.

## 6. Validation

변경 후 다음을 검증한다.

- `AGENTS.md`가 150~200줄 범위이며 220줄 이하인지 확인한다.
- 기존 Coding Principles 10개가 새 규칙에 의미상 포함되는지 대조한다.
- Specification-first, Tool-first, Provider isolation, On-device first, Flutter wrapper 규칙이 존재하는지 검색한다.
- `AGENTS.md`와 workflow 문서에 같은 설명 문단이 중복되지 않는지 검토한다.
- 모든 로컬 Markdown 링크가 존재하는 파일을 가리키는지 확인한다.
- heading 구조, placeholder, trailing whitespace와 빈 링크를 검사한다.
- 변경 파일이 `AGENTS.md`, workflow 문서, 설계·계획 문서로 제한되는지 확인한다.
- 독립 reviewer가 누락된 필수 규칙과 남은 불필요한 중복을 검토한다.

## 7. Git and Delivery

- 최신 `origin/main`에서 만든 `codex/agents-guide-refactor` 브랜치에서 작업한다.
- 기존 PR #1에는 변경을 추가하지 않는다.
- 구현 및 독립 리뷰가 완료되면 `main`을 base로 새 Pull Request를 생성한다.
- PR에는 `AGENTS.md` line count 변화, 이동된 workflow 책임, 의미 보존 검증 결과를 기록한다.

## 8. Completion Criteria

- `AGENTS.md`가 핵심 불변 규칙과 문서 routing만으로 이해 가능하다.
- 상세 실행 절차가 `AI_AGENT_WORKFLOW.md`에서 순차적 checklist로 제공된다.
- 기존 핵심 원칙과 Coding Principles의 의미가 손실되지 않는다.
- 제품·아키텍처·규격·기술·저장소 상세 설명이 책임 문서와 중복되지 않는다.
- 모든 링크와 검증이 통과한다.
- 변경이 별도 신규 PR로 제공된다.
