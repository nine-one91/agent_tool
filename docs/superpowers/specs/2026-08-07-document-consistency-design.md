# AgentTool 문서 정합성 정리 설계

> Date: 2026-08-07
> Status: Approved for planning
> Scope: Existing documentation only

## 1. 목적

현재 AgentTool 문서에서 중복 서술로 인해 달라진 공통 계약과 목표 저장소 구조를 하나의 의미로 통일한다. 이번 작업은 문서 정합성만 다루며 SDK, JSON Schema, CI, conformance fixture 또는 플랫폼 scaffold를 구현하지 않는다.

## 2. 문서별 책임

- `docs/SPECIFICATION.md`: 플랫폼이 준수해야 하는 규범적 계약
- `docs/PRD.md`: 제품 목적, 범위, 사용자와 성공 기준
- `docs/ARCHITECTURE.md`: Runtime 구성 요소와 실행 데이터 흐름
- `docs/PROJECT_STRUCTURE.md`: 목표 디렉터리 구조와 의존성 규칙
- `docs/TECH_STACK.md`: 기술 선택, 선택 이유와 보류된 결정
- `AGENTS.md`: 저장소 작업자가 따라야 하는 핵심 원칙

계약 표현이 충돌하면 `docs/SPECIFICATION.md`를 기준으로 정규화한다. 디렉터리 구조가 충돌하면 `docs/PROJECT_STRUCTURE.md`를 기준으로 정규화한다. 제품 범위 또는 기술 선택은 각 책임 문서의 결정을 유지한다.

## 3. 정규화할 공통 계약

### Tool Definition

필수 필드는 `name`, `description`, `inputSchema`다. 선택 필드는 `outputSchema`, `policy`, `metadata`다. `executor`는 직렬화되는 Tool Definition 필드가 아니라 플랫폼 Runtime이 Tool을 등록할 때 연결하는 실행 정보다.

### Naming

- JSON property: `camelCase`
- Tool name: `snake_case`
- 직렬화되는 enum value: `snake_case`

Session 상태는 다음 값으로 통일한다.

```text
idle
running
waiting_for_tool
waiting_for_confirmation
completed
failed
cancelled
```

### Confirmation

`ConfirmationRequest` 자체의 식별 필드는 `id`다. 해당 요청을 참조하는 `ConfirmationResult`는 `confirmationId`를 사용한다. `toolCallId`는 Confirmation이 차단하고 있는 원래 ToolCall을 참조한다.

### Output Validation

Tool에 `outputSchema`가 없으면 Output Schema Validation을 수행하지 않는다. `outputSchema`가 있으면 Executor의 성공 결과를 `ToolResult`로 모델에 반환하기 전에 검증한다. 검증 실패 시 성공 결과로 전달하지 않고 공통 오류로 정규화한다. 정확한 오류 코드 추가 여부는 실제 JSON Schema 설계 단계에서 결정하되, 문서에서는 조건부 검증 lifecycle을 일관되게 표현한다.

### Repository Layout

목표 구조는 `docs/PROJECT_STRUCTURE.md`의 다음 경계를 기준으로 한다.

```text
spec/docs
spec/schemas
spec/examples
sdk/android
sdk/ios
sdk/flutter
sdk/web
conformance
examples
scripts
tooling
```

아직 존재하지 않는 `README.md`, `ROADMAP.md`, `ADR.md`, `spec/` 및 SDK 디렉터리는 현재 파일처럼 기술하지 않고 명시적인 목표 구조 또는 향후 산출물로 표현한다.

## 4. 계속 보류할 결정

다음 항목은 문서 정합성 작업에서 임의로 확정하지 않는다.

- Android의 구체적인 GenAI/agent API와 최소 지원 환경
- Apple Foundation Models adapter의 세부 API
- Context Scope의 MVP 포함 여부와 schema
- Tool metadata의 확장 규칙
- Permission 표현의 최종 구조
- Confirmation 표시 정보의 생성 책임
- Flutter platform channel과 Pigeon 중 최종 선택
- Web 기본 Model Adapter
- MCP export 및 transport 범위
- Parallel Tool Calling
- Session persistence

이 항목은 PoC 또는 별도 Specification/ADR 작업을 통해 결정한다.

## 5. 파일별 변경 범위

- `docs/PRD.md`: Tool 필수·선택 정보와 목표 저장소 구조를 정규화한다.
- `docs/ARCHITECTURE.md`: Session enum, Web Tool 이름, Confirmation 식별자, 조건부 Output Validation, 목표 문서 트리를 정규화한다.
- `docs/SPECIFICATION.md`: Confirmation 식별 관계와 조건부 Output Validation 규칙을 명확히 하고 해결된 Open Question을 제거한다.
- `docs/TECH_STACK.md`: 오래된 루트 `schemas/` 구조를 표준 `spec/` 모노레포 구조로 정규화한다.
- `docs/PROJECT_STRUCTURE.md`: 현재 저장소와 목표 구조의 표현을 명확히 구분한다.
- `AGENTS.md`: 위 공통 계약과 직접 충돌하는 표현이 확인되는 경우에만 최소 수정한다.

관련 없는 문장 재작성이나 전면적인 문서 재구성은 하지 않는다.

## 6. 검증

변경 후 다음을 확인한다.

1. 전체 문서에서 충돌하던 Tool 필드, Confirmation 식별자, Session enum과 저장소 경로를 검색한다.
2. `SPECIFICATION.md`의 계약과 PRD/Architecture의 예제가 일치하는지 비교한다.
3. `PROJECT_STRUCTURE.md`와 다른 문서의 목표 트리가 일치하는지 비교한다.
4. `TBD`, `TODO`와 의미가 불명확한 임시 표현을 검사한다.
5. Git diff에서 승인된 문서 외 코드, schema, CI 또는 scaffold가 추가되지 않았는지 확인한다.

## 7. 완료 조건

- 공통 계약이 문서마다 같은 필수 필드와 명명 규칙을 사용한다.
- Confirmation과 Session lifecycle 예제가 같은 식별 및 상태 semantic을 사용한다.
- Output Validation은 `outputSchema`가 존재할 때만 수행되는 것으로 일관되게 설명된다.
- 모든 목표 저장소 트리가 `spec/docs`, `spec/schemas`, `spec/examples` 구조를 따른다.
- PoC가 필요한 결정은 확정된 계약처럼 표현되지 않는다.
- 기존 문서 외 SDK, schema, CI, conformance 또는 플랫폼 scaffold를 만들지 않는다.
