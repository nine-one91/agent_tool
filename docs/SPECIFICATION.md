# AgentTool — Specification

> Status: Draft  
> Version: 0.1.0  
> Product: AgentTool  
> Document Type: Platform-Independent Specification

---

# 1. Purpose

이 문서는 AgentTool의 플랫폼 독립적인 공통 규격을 정의한다.

AgentTool은 Android, iOS, Flutter, Web에서 서로 다른 언어와 AI Provider를 사용한다.

따라서 특정 플랫폼 구현체가 AgentTool의 기준이 되어서는 안 된다.

AgentTool의 Source of Truth는 본 Specification이다.

각 플랫폼 SDK는 이 Specification에서 정의한 Semantic을 유지해야 한다.

```text
AgentTool Specification

          ↓

┌─────────┼─────────┬─────────┐
▼         ▼         ▼         ▼

Android   iOS     Flutter     Web
```

---

# 2. Design Goals

Specification은 다음 목표를 가진다.

1. 모든 플랫폼에서 동일한 Tool Semantic을 제공한다.
2. 특정 Foundation Model Provider에 종속되지 않는다.
3. MCP Tool과 가능한 한 호환 가능한 구조를 유지한다.
4. Tool 실행 전에 Validation과 Policy Evaluation을 강제할 수 있다.
5. Side Effect가 있는 작업에 Confirmation을 적용할 수 있다.
6. Application Context를 모델에 안전하게 제공할 수 있다.
7. Multi-step Tool Calling을 지원한다.
8. 플랫폼별 구현 차이를 허용하되 외부 동작은 일관되게 유지한다.

---

# 3. Core Entities

AgentTool Specification의 핵심 Entity는 다음과 같다.

```text
AgentTool Specification

├── Tool
├── ToolCall
├── ToolResult
├── Context
├── Policy
├── ConfirmationRequest
├── ConfirmationResult
├── AgentSession
├── AgentEvent
└── AgentError
```

---

# 4. Tool

Tool은 Application이 AI Agent에게 제공하는 실행 가능한 Capability다.

예:

```text
search_order

get_order

create_dispatch

cancel_dispatch

calculate_fare
```

Tool은 Application의 실제 비즈니스 기능을 표현한다.

Tool은 UI Element를 표현하지 않는다.

Bad:

```text
click_order_button

tap_dispatch_tab

scroll_to_bottom
```

Good:

```text
create_order

cancel_dispatch

get_dispatch
```

---

# 5. Tool Definition

Tool은 최소 다음 Property를 가진다.

```text
name

description

inputSchema
```

선택적으로 다음 Property를 가진다.

```text
outputSchema

policy

metadata
```

개념적인 JSON 표현:

```json
{
  "name": "create_dispatch",
  "description": "신규 배차를 생성합니다.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "pickup": {
        "type": "string"
      },
      "destination": {
        "type": "string"
      }
    },
    "required": [
      "pickup",
      "destination"
    ]
  },
  "policy": {
    "riskLevel": "high",
    "confirmation": "required"
  }
}
```

---

# 6. Tool Name

Tool `name`은 다음 규칙을 따른다.

권장 형태:

```text
snake_case
```

예:

```text
create_dispatch

cancel_dispatch

get_current_order

calculate_fare
```

Tool 이름은 Application 내에서 고유해야 한다.

Tool 이름은 사람이 읽을 수 있고 의미를 유추할 수 있어야 한다.

다음과 같은 이름은 피한다.

```text
tool_001

do_action

execute_task

handler
```

---

# 7. Tool Description

`description`은 Foundation Model이 Tool의 목적을 이해할 수 있도록 제공한다.

예:

```text
신규 배차를 생성합니다.
```

좋은 Description은 다음 정보를 포함할 수 있다.

- Tool이 무엇을 하는지
- 언제 사용해야 하는지
- 언제 사용하면 안 되는지
- 중요한 제한사항

예:

```text
신규 배차를 생성합니다.
배차에 필요한 필수 정보가 모두 준비된 경우에만 호출합니다.
단순 조회에는 사용하지 않습니다.
```

Description은 UI Label이 아니라 Capability Semantic을 설명해야 한다.

---

# 8. Input Schema

Tool의 Input은 JSON Schema 기반으로 정의한다.

기본적으로 JSON Schema Object 형태를 사용한다.

예:

```json
{
  "type": "object",
  "properties": {
    "pickup": {
      "type": "string"
    },
    "destination": {
      "type": "string"
    },
    "vehicleType": {
      "type": "string"
    }
  },
  "required": [
    "pickup",
    "destination"
  ]
}
```

모델이 생성한 Argument는 Tool 실행 전에 반드시 Input Schema Validation을 거쳐야 한다.

---

# 9. Output Schema

Tool은 선택적으로 `outputSchema`를 정의할 수 있다.

예:

```json
{
  "type": "object",
  "properties": {
    "dispatchId": {
      "type": "string"
    },
    "status": {
      "type": "string"
    }
  },
  "required": [
    "dispatchId",
    "status"
  ]
}
```

초기 구현에서는 Output Schema를 Optional로 한다.

`outputSchema`가 없는 Tool은 Output Schema Validation을 생략한다. `outputSchema`가 있는 Tool은 성공한 ToolResult의 `content`를 Model에 반환하기 전에 Output Schema Validation을 수행한다. 검증에 실패하면 성공 결과로 전달하지 않고 AgentTool 오류로 정규화한다.

---

# 10. Tool Executor

Tool Definition은 Runtime에서 실제 Executor와 연결된다.

```text
Tool Definition
      +
Executor
```

예:

```text
create_dispatch
      ↓
DispatchUseCase.create()
```

Executor 자체는 JSON Schema에 포함하지 않는다.

Executor는 각 플랫폼 Runtime 내부에 존재한다.

---

# 11. Tool Registry

AgentTool Runtime은 Application이 등록한 Tool을 Tool Registry에 보관한다.

예:

```text
ToolRegistry

├── get_order
├── resolve_location
├── validate_dispatch
├── prepare_dispatch
├── create_dispatch
└── cancel_dispatch
```

Model은 Registry에 등록된 Tool만 호출할 수 있다.

등록되지 않은 Tool Call은 실행하지 않는다.

---

# 12. Tool Registration

개념적인 등록 흐름:

```text
Application

↓

Tool Definition

↓

Tool Executor

↓

AgentTool.registerTool()

↓

Tool Registry
```

플랫폼별 API는 달라도 Semantic은 동일해야 한다.

Android 예:

```text
registerTool(...)
```

iOS 예:

```text
registerTool(...)
```

Flutter 예:

```text
registerTool(...)
```

Web 예:

```text
registerTool(...)
```

---

# 13. ToolCall

ToolCall은 Foundation Model이 특정 Tool의 실행을 요청한 상태다.

ToolCall은 최소 다음 Property를 가진다.

```text
id

toolName

arguments
```

예:

```json
{
  "id": "call_001",
  "toolName": "create_dispatch",
  "arguments": {
    "pickup": "평택",
    "destination": "부산",
    "vehicleType": "5t_wingbody"
  }
}
```

---

# 14. ToolCall ID

`id`는 하나의 Agent Session 내에서 ToolCall을 식별한다.

ToolResult는 동일한 `toolCallId`를 사용해야 한다.

```text
ToolCall

id = call_001

↓

ToolResult

toolCallId = call_001
```

ID 생성 방식은 플랫폼 구현체에 맡긴다.

단, 하나의 Session 내에서 충돌해서는 안 된다.

---

# 15. ToolCall Validation

ToolCall을 실행하기 전에 반드시 다음 순서를 따른다.

```text
ToolCall

↓

Tool Exists?

↓

Arguments Parse

↓

Input Schema Validation

↓

Policy Evaluation

↓

Confirmation

↓

Execution
```

Validation에 실패하면 Tool Executor를 호출하지 않는다.

---

# 16. Unknown Tool

Model이 Registry에 존재하지 않는 Tool을 호출한 경우:

```text
TOOL_NOT_FOUND
```

오류를 반환한다.

Unknown Tool을 추측하여 다른 Tool로 자동 매핑해서는 안 된다.

---

# 17. ToolResult

ToolResult는 Tool 실행 결과를 나타낸다.

기본 Property:

```text
toolCallId

status
```

선택 Property:

```text
content

error

metadata
```

성공 예:

```json
{
  "toolCallId": "call_001",
  "status": "success",
  "content": {
    "dispatchId": "D-38291"
  }
}
```

---

# 18. ToolResult Status

초기 상태 값:

```text
success

error

cancelled
```

향후 필요에 따라 확장할 수 있다.

---

# 19. ToolResult Error

실패 예:

```json
{
  "toolCallId": "call_001",
  "status": "error",
  "error": {
    "code": "TOOL_EXECUTION_FAILED",
    "message": "배차 생성에 실패했습니다."
  }
}
```

ToolResult Error는 AgentTool 공통 Error Semantic을 따른다.

---

# 20. Context

Context는 현재 Application의 상태 중 Agent가 사용자 요청을 이해하는 데 필요한 정보다.

예:

```json
{
  "screen": "dispatch_detail",
  "dispatchId": "D-38291"
}
```

사용자:

```text
"이 배차 취소해줘."
```

Agent는 Context를 사용하여 `dispatchId`를 해결할 수 있다.

---

# 21. Explicit Context Principle

AgentTool은 Application 상태를 자동으로 탐색하는 것을 기본 전략으로 하지 않는다.

Application이 필요한 Context를 명시적으로 제공한다.

```text
Application
    ↓
Explicit Context
    ↓
AgentTool
    ↓
Model
```

다음 방식은 기본 전략이 아니다.

```text
AgentTool
 ↓
DOM / Widget Tree 탐색
 ↓
Context 추론
```

---

# 22. Context Structure

초기 Context는 JSON Object 형태를 사용한다.

예:

```json
{
  "screen": "order_detail",
  "orderId": "O-123",
  "customerId": "C-100",
  "selectedItems": [
    "ITEM-1",
    "ITEM-2"
  ]
}
```

Context Schema를 엄격하게 고정하지 않는다.

Application은 자신의 Domain에 필요한 Context Key를 정의할 수 있다.

---

# 23. Context Scope

장기적으로 다음 Scope를 지원할 수 있다.

```text
global

screen

session

temporary
```

예:

```text
global

userId
organizationId
locale


screen

screen
orderId


session

draftDispatch


temporary

selectedItems
```

초기 MVP에서는 Scope 지원을 단순화할 수 있다.

---

# 24. Context Priority

동일한 Key가 여러 Scope에 존재하는 경우 우선순위가 필요하다.

초기 권장 우선순위:

```text
temporary
    ↓
session
    ↓
screen
    ↓
global
```

더 좁은 Scope가 더 넓은 Scope를 Override한다.

---

# 25. Context Privacy

Context에는 사용자 요청 처리에 필요한 최소한의 데이터만 포함한다.

불필요한 개인정보 또는 민감정보를 Model Context에 포함하지 않는다.

Cloud Model Adapter 사용 시 Context가 외부로 전송될 수 있으므로 Application이 이를 제어할 수 있어야 한다.

---

# 26. Policy

Policy는 Tool 실행에 적용되는 Runtime 규칙이다.

초기 Policy는 최소 다음 Property를 고려한다.

```text
riskLevel

confirmation

permission
```

예:

```json
{
  "riskLevel": "high",
  "confirmation": "required"
}
```

---

# 27. Risk Level

초기 Risk Level:

```text
low

medium

high
```

예:

```text
LOW

search_order
get_dispatch


MEDIUM

add_to_cart
update_preference


HIGH

create_order
create_dispatch
cancel_dispatch
delete_account
```

Risk Level은 Tool의 Side Effect와 되돌리기 어려운 정도를 표현한다.

---

# 28. Confirmation Policy

초기 Confirmation Policy:

```text
none

required
```

향후 다음 값도 고려할 수 있다.

```text
recommended

application_defined
```

MVP에서는 `none`과 `required`만 지원해도 된다.

---

# 29. Permission

Tool은 선택적으로 Permission을 요구할 수 있다.

예:

```json
{
  "permission": [
    "dispatch:create"
  ]
}
```

Permission 의미는 Application이 정의할 수 있다.

AgentTool은 Application 인증/인가 시스템을 대체하지 않는다.

Permission 확인 결과를 Tool 실행 Gate로 사용할 수 있도록 한다.

---

# 30. Policy Evaluation

Tool 실행 전 다음 과정이 수행된다.

```text
ToolCall

↓

Tool Policy

↓

Permission Check

↓

Risk Evaluation

↓

Confirmation Requirement

↓

Execution Decision
```

Policy Evaluation 실패 시 Executor는 실행되지 않는다.

---

# 31. ConfirmationRequest

Confirmation이 필요한 Tool은 실행 전에 ConfirmationRequest를 생성한다.

개념적인 구조:

```json
{
  "id": "confirm_001",
  "toolCallId": "call_001",
  "toolName": "create_dispatch",
  "arguments": {
    "pickup": "평택",
    "destination": "부산"
  }
}
```

선택적으로 UI 표시용 정보를 포함할 수 있다.

```json
{
  "title": "배차를 등록할까요?",
  "description": "평택에서 부산까지 배차를 생성합니다."
}
```

---

# 32. Confirmation UI

AgentTool은 특정 Confirmation UI를 강제하지 않는다.

```text
AgentTool Runtime

↓

ConfirmationRequest

↓

Application

↓

Application UI

↓

User Decision
```

각 Application은 자신의 Design System을 사용할 수 있다.

---

# 33. ConfirmationResult

ConfirmationResult는 사용자 결정 결과다.

`ConfirmationResult.confirmationId`는 해당 `ConfirmationRequest.id`를 참조한다.

예:

```json
{
  "confirmationId": "confirm_001",
  "approved": true
}
```

거절:

```json
{
  "confirmationId": "confirm_001",
  "approved": false
}
```

거절된 ToolCall은 실행하면 안 된다.

---

# 34. Confirmation Rejection

사용자가 Confirmation을 거절한 경우:

```text
CONFIRMATION_REJECTED
```

Semantic으로 처리한다.

Agent는 사용자에게 작업이 실행되지 않았음을 설명할 수 있다.

---

# 35. AgentSession

AgentSession은 하나의 사용자 요청 또는 대화 흐름을 관리한다.

최소 Property 후보:

```text
id

status

toolCalls

toolResults
```

개념적 상태:

```text
idle

running

waiting_for_tool

waiting_for_confirmation

completed

failed

cancelled
```

---

# 36. Session Lifecycle

```text
Session Created

↓

User Input

↓

Model Turn

↓

Tool Call / Final Response

↓

Tool Execution

↓

Model Turn

↓

...

↓

Session Completed
```

---

# 37. Multi-Tool Execution

AgentSession은 하나의 요청에서 여러 ToolCall을 처리할 수 있다.

예:

```text
resolve_location

↓

get_vehicle_types

↓

validate_dispatch

↓

prepare_dispatch

↓

create_dispatch
```

각 ToolResult는 다음 Model Turn에 제공된다.

---

# 38. Maximum Tool Turns

무한 실행 방지를 위해 Session은 최대 Tool Turn 수를 가져야 한다.

권장 기본값:

```text
8
```

최대 횟수를 초과한 경우:

```text
MAX_TOOL_TURNS_EXCEEDED
```

오류로 종료한다.

실제 기본값은 구현 과정에서 조정할 수 있다.

---

# 39. Tool Execution Order

기본적으로 하나의 Session에서 ToolCall은 순차적으로 실행한다.

```text
ToolCall A

↓

ToolResult A

↓

ToolCall B
```

Parallel Tool Calling은 향후 확장 기능으로 고려한다.

MVP에서는 순차 실행을 우선한다.

---

# 40. AgentEvent

Application은 Agent Runtime 상태를 관찰할 수 있어야 한다.

AgentEvent 후보:

```text
session_started

model_started

model_completed

tool_selected

tool_validation_failed

tool_execution_started

tool_execution_completed

confirmation_requested

confirmation_completed

session_completed

session_failed
```

---

# 41. AgentEvent Payload

AgentEvent는 선택적인 Payload를 가질 수 있다.

예:

```json
{
  "type": "tool_execution_started",
  "sessionId": "session_001",
  "toolCallId": "call_001",
  "toolName": "create_dispatch"
}
```

---

# 42. Error Model

AgentTool은 플랫폼 독립적인 Error Semantic을 제공한다.

초기 Error Code:

```text
MODEL_UNAVAILABLE

MODEL_EXECUTION_FAILED

TOOL_NOT_FOUND

INVALID_ARGUMENTS

SCHEMA_VALIDATION_FAILED

POLICY_DENIED

PERMISSION_DENIED

CONFIRMATION_REJECTED

TOOL_EXECUTION_FAILED

TIMEOUT

CANCELLED

MAX_TOOL_TURNS_EXCEEDED

INTERNAL_ERROR
```

---

# 43. Provider Error Mapping

플랫폼별 Error는 AgentTool Error로 Mapping한다.

```text
Apple Foundation Models Error
             \
              → AgentTool Error
             /
Gemini Nano Error
```

Provider-specific Error를 Public Semantic으로 직접 노출하지 않는다.

단, Debugging을 위해 원본 Error를 내부 Metadata에 유지할 수 있다.

---

# 44. Model Adapter Contract

Model Adapter는 실제 Foundation Model Provider와 AgentTool Runtime을 연결한다.

최소 Capability:

```text
checkAvailability

createSession

sendUserInput

provideTools

provideContext

receiveToolCall

sendToolResult

receiveFinalResponse

cancel
```

---

# 45. Model Availability

Model Availability는 최소 다음 Semantic을 고려한다.

```text
available

unsupported_os

unsupported_device

model_not_ready

disabled

unavailable

unknown
```

플랫폼별 세부 상태는 위 Semantic으로 Mapping한다.

---

# 46. Provider Independence

다음 Provider별 타입은 AgentTool Specification에 포함하지 않는다.

예:

```text
Apple SystemLanguageModel

Google ADK Tool

Gemini Nano specific type

OpenAI ToolCall
```

이들은 Provider Adapter 내부 구현 상세다.

---

# 47. MCP Compatibility

Tool Definition은 가능한 한 MCP Tool과 유사한 구조를 유지한다.

핵심 필드:

```text
name

description

inputSchema
```

AgentTool 고유 기능은 Extension 또는 Metadata로 표현하는 방향을 우선 고려한다.

예:

```json
{
  "name": "create_dispatch",
  "description": "신규 배차를 생성합니다.",
  "inputSchema": {
    "type": "object"
  },
  "metadata": {
    "agentTool": {
      "riskLevel": "high",
      "confirmation": "required"
    }
  }
}
```

정확한 MCP Mapping 방식은 추후 별도 문서에서 정의한다.

---

# 48. MCP Export

장기적으로 AgentTool Tool Registry를 MCP Server Capability로 Export할 수 있어야 한다.

```text
AgentTool Tool Registry

         │
    ┌────┴────┐
    ▼         ▼

Embedded    MCP
Agent       Export
```

MCP Export는 AgentTool Runtime 내부 동작과 분리한다.

---

# 49. Serialization

공통 Specification Entity는 가능한 한 JSON으로 직렬화 가능해야 한다.

대상:

```text
Tool Definition

ToolCall

ToolResult

Context

Policy

ConfirmationRequest

ConfirmationResult

AgentEvent

AgentError
```

Executor와 같은 Runtime Function Reference는 직렬화 대상이 아니다.

---

# 50. JSON Naming

JSON Property는 기본적으로 `camelCase`를 사용한다.

예:

```json
{
  "toolCallId": "call_001",
  "riskLevel": "high"
}
```

Tool `name` 자체는 `snake_case`를 권장한다.

---

# 51. Versioning

Specification 자체는 Semantic Versioning을 사용한다.

예:

```text
0.1.0

0.2.0

1.0.0
```

SDK는 자신이 지원하는 Specification Version을 명시해야 한다.

예:

```text
AgentTool Android SDK 0.3.0

supports AgentTool Spec 0.2.x
```

초기 프로젝트에서는 SDK와 Spec 버전을 동일하게 유지해도 된다.

---

# 52. Backward Compatibility

1.0 이전에는 Breaking Change를 허용한다.

단, 중요한 Schema 변경은 문서화한다.

1.0 이후에는 다음 원칙을 따른다.

```text
Patch
→ Breaking Change 금지

Minor
→ Backward-compatible 기능 추가

Major
→ Breaking Change 허용
```

---

# 53. Platform Implementation Contract

각 플랫폼 SDK는 최소 다음 기능을 제공해야 한다.

```text
Tool Registration

Tool Unregistration

Context Update

Model Availability Check

Agent Session Start

Tool Call Execution

Confirmation Handling

Cancellation

Agent Events

Error Mapping
```

---

# 54. Flutter Bridge Contract

Flutter Plugin은 Native SDK와 다음 Semantic을 교환해야 한다.

```text
Tool Definition

ToolCall

ToolResult

Context

ConfirmationRequest

ConfirmationResult

AgentEvent

AgentError
```

Bridge Protocol 역시 AgentTool Specification을 기반으로 한다.

---

# 55. Web Contract

Web SDK에서도 동일한 Tool Semantic을 사용한다.

예:

```typescript
agent.registerTool({
  name: "create_dispatch",
  description: "신규 배차를 생성합니다.",
  inputSchema: {},
  execute: async (args) => {
    return dispatchService.create(args);
  }
});
```

Web만을 위한 Tool Semantic을 별도로 만들지 않는다.

---

# 56. Conformance

모든 SDK는 공통 Conformance Test를 통과해야 한다.

공통 테스트 케이스 예:

```text
Valid Tool Definition

Invalid Tool Definition

Valid Arguments

Invalid Arguments

Unknown Tool

Confirmation Required

Confirmation Rejected

Tool Success

Tool Error
```

---

# 57. Conformance Test Data

공통 JSON fixture를 사용한다.

예:

```text
conformance/

├── tools/
│   ├── valid-tool.json
│   └── invalid-tool.json
│
├── calls/
│   ├── valid-call.json
│   ├── invalid-arguments.json
│   └── unknown-tool.json
│
└── policies/
    ├── confirmation-required.json
    └── confirmation-none.json
```

각 SDK는 동일한 fixture를 이용해 테스트한다.

---

# 58. Initial Tool Example

```json
{
  "name": "create_dispatch",
  "description": "필수 배차 정보가 준비된 경우 신규 배차를 생성합니다.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "pickup": {
        "type": "string"
      },
      "destination": {
        "type": "string"
      },
      "vehicleType": {
        "type": "string"
      },
      "cargoWeightKg": {
        "type": "number",
        "minimum": 0
      }
    },
    "required": [
      "pickup",
      "destination",
      "vehicleType"
    ]
  },
  "policy": {
    "riskLevel": "high",
    "confirmation": "required"
  }
}
```

---

# 59. Example Context

```json
{
  "screen": "order_detail",
  "orderId": "O-20260807-001",
  "customerId": "C-100"
}
```

사용자:

```text
"이 주문으로 배차 만들어줘."
```

Agent는 Context의 `orderId`를 사용하여 필요한 Tool을 호출할 수 있다.

---

# 60. Example Multi-Tool Session

사용자 입력:

```text
"평택에서 부산으로 5톤 윙바디 배차해줘."
```

ToolCall:

```json
{
  "id": "call_001",
  "toolName": "resolve_location",
  "arguments": {
    "query": "평택"
  }
}
```

ToolResult:

```json
{
  "toolCallId": "call_001",
  "status": "success",
  "content": {
    "locationId": "LOC-001",
    "name": "평택"
  }
}
```

다음 ToolCall:

```json
{
  "id": "call_002",
  "toolName": "resolve_location",
  "arguments": {
    "query": "부산"
  }
}
```

이후:

```text
validate_dispatch

↓

prepare_dispatch

↓

Confirmation

↓

create_dispatch
```

순서로 진행할 수 있다.

---

# 61. Safety Requirements

모든 플랫폼 구현은 다음 규칙을 지켜야 한다.

1. 존재하지 않는 Tool은 실행하지 않는다.
2. Schema Validation에 실패한 Tool은 실행하지 않는다.
3. `confirmation = required`인 Tool은 승인 전 실행하지 않는다.
4. Permission이 거절된 Tool은 실행하지 않는다.
5. Model Output을 신뢰 가능한 Application Input으로 직접 취급하지 않는다.
6. Business Validation은 Application Domain Layer에서 다시 수행한다.
7. Application이 등록하지 않은 기능을 Agent가 임의 실행할 수 없도록 한다.

---

# 62. Non-Goals

Specification은 다음을 정의하지 않는다.

- Foundation Model 내부 Prompt 구조
- Apple Foundation Models의 구체적 API 사용법
- Gemini Nano의 구체적 API 사용법
- Cloud Provider Request Format
- Application UI 디자인
- Business Domain Validation Rule
- Authentication 구현
- Authorization 저장 방식
- Backend API Protocol
- Database Structure

이 항목들은 플랫폼 또는 Application 구현 영역이다.

---

# 63. Open Questions

현재 확정되지 않은 Specification 항목:

```text
Tool outputSchema를 필수화할 것인가?

Tool Metadata 구조는 어떻게 정의할 것인가?

MCP annotations와 AgentTool metadata를 어떻게 매핑할 것인가?

Context에 Schema를 적용할 것인가?

Context Scope를 MVP에 포함할 것인가?

Permission을 String 기반으로 유지할 것인가?

Confirmation UI Metadata를 Tool이 제공할 것인가?

Parallel Tool Calling을 언제 지원할 것인가?

ToolResult content는 항상 JSON이어야 하는가?

Session History Serialization을 지원할 것인가?
```

PoC 결과를 바탕으로 결정한다.

---

# 64. MVP Specification Scope

MVP에서는 다음 Entity만 필수 구현한다.

```text
Tool

ToolCall

ToolResult

Context

Policy

ConfirmationRequest

ConfirmationResult

AgentError
```

다음 기능은 단순화한다.

```text
Context Scope
→ 단일 Context Map

Risk Level
→ low / medium / high

Confirmation
→ none / required

Execution
→ Sequential only

Session
→ In-memory only

Output Schema
→ Optional
```

---

# 65. Initial JSON Schemas

향후 다음 파일을 별도로 생성한다.

```text
spec/schemas/

├── tool.schema.json
├── tool-call.schema.json
├── tool-result.schema.json
├── context.schema.json
├── policy.schema.json
├── confirmation-request.schema.json
├── confirmation-result.schema.json
└── error.schema.json
```

이 문서는 각 JSON Schema가 표현해야 할 Semantic을 정의한다.

---

# 66. Specification Principles

새로운 Concept을 AgentTool에 추가할 때 다음 질문을 확인한다.

```text
이 Concept이 Android에서 표현 가능한가?

iOS에서 표현 가능한가?

Flutter Bridge로 전달 가능한가?

Web에서 표현 가능한가?

JSON으로 직렬화 가능한가?

특정 AI Provider에 종속되어 있지 않은가?

MCP와 불필요하게 충돌하지 않는가?
```

하나 이상의 질문에 문제가 있다면 Platform Extension 또는 Provider Extension으로 분리하는 것을 우선 검토한다.

---

# 67. Final Summary

AgentTool Specification의 핵심 흐름은 다음과 같다.

```text
Application

↓

Register Tool

↓

Tool Registry

↓

User Input + Context

↓

Foundation Model

↓

ToolCall

↓

Schema Validation

↓

Policy Evaluation

↓

Confirmation

↓

Tool Executor

↓

Application Domain Logic

↓

ToolResult

↓

Foundation Model

↓

Final Response
```

AgentTool Specification은 Foundation Model이 Application의 실제 기능을 안전하고 일관된 방식으로 호출할 수 있도록 하는 Platform-Independent Contract다.
