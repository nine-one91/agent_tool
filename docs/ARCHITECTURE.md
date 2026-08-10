# AgentTool — Architecture

> Status: Draft  
> Version: 0.1.0  
> Product: AgentTool  
> Document Type: Architecture Design

---

# 1. Architecture Goals

AgentTool의 Architecture는 다음 목표를 만족해야 한다.

1. 플랫폼별 AI API 차이를 SDK 내부에서 흡수한다.
2. Android, iOS, Flutter, Web이 동일한 Tool 개념을 사용한다.
3. 특정 Foundation Model Provider에 종속되지 않는다.
4. Application의 기존 Domain Logic을 그대로 재사용할 수 있다.
5. UI Automation 없이 Tool Calling만으로 기능을 실행한다.
6. Tool 실행 전 Validation, Policy, Confirmation을 적용할 수 있다.
7. Multi-step Tool Calling을 지원한다.
8. On-device AI를 우선 사용한다.
9. MCP와의 호환 가능성을 유지한다.
10. 플랫폼별 SDK가 독립적으로 발전할 수 있어야 한다.

---

# 2. High-Level Architecture

AgentTool의 전체 구조는 다음과 같다.

```text
┌──────────────────────────────────────┐
│           Existing Application       │
│                                      │
│  UI / View                           │
│      │                               │
│      ▼                               │
│  UseCase / Service / Domain Logic    │
│      ▲                     ▲         │
│      │                     │         │
│   UI Action              Tool        │
│                            ▲         │
└────────────────────────────┼─────────┘
                             │
                    ┌────────▼────────┐
                    │   AgentTool     │
                    │    Runtime      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Model Adapter   │
                    └────────┬────────┘
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
      Apple Foundation   Gemini Nano      Cloud LLM
           Models
```

AgentTool은 UI와 Domain Logic 사이에 새로운 비즈니스 계층을 만드는 것이 아니다.

AI가 기존 Domain Logic을 호출할 수 있도록 Tool 인터페이스를 추가한다.

---

# 3. Core Architecture Principle

가장 중요한 원칙은 다음과 같다.

```text
UI Action
    │
    ▼
Domain Logic
    ▲
    │
Agent Tool
```

UI와 Agent는 동일한 UseCase 또는 Service를 호출한다.

다음 구조는 지양한다.

```text
UI Logic
    ↓
Business Logic A


Agent Logic
    ↓
Business Logic B
```

AI용 비즈니스 로직을 별도로 복제하지 않는다.

---

# 4. Main Components

AgentTool Runtime은 기본적으로 다음 Component로 구성된다.

```text
AgentTool Runtime

├── Agent Session
├── Tool Registry
├── Context Store
├── Model Adapter
├── Tool Call Parser
├── Schema Validator
├── Policy Engine
├── Confirmation Manager
├── Tool Executor
├── Result Mapper
├── Event / Observability
└── Error Mapper
```

---

# 5. Agent Session

Agent Session은 하나의 사용자 요청 흐름을 관리한다.

예:

```text
User:
"내일 평택에서 부산으로 배차해줘."

Session Start
    ↓
Model Turn
    ↓
Tool Call
    ↓
Tool Result
    ↓
Model Turn
    ↓
Tool Call
    ↓
Tool Result
    ↓
Final Response
    ↓
Session End
```

Session은 최소 다음 상태를 관리할 수 있어야 한다.

```text
id

userInput

currentContext

toolCalls

toolResults

confirmationState

modelTurns

status
```

가능한 Session 상태:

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

# 6. Tool Registry

Tool Registry는 현재 Application이 Agent에게 제공한 Tool 목록을 관리한다.

예:

```text
ToolRegistry

├── get_current_order
├── resolve_location
├── get_vehicle_types
├── validate_dispatch
├── prepare_dispatch
├── create_dispatch
└── cancel_dispatch
```

Tool Registry가 Model Adapter에 제공하는 직렬화된 Tool Definition은 다음과 같이 구분한다.

```text
Required Definition

name

description

inputSchema

Optional Definition

outputSchema

policy

metadata

Runtime Registration

executor
```

`name`, `description`, `inputSchema`는 필수 Definition 필드다. `outputSchema`, `policy`, `metadata`는 선택 Definition 필드다. `executor`는 Tool Definition에 직렬화하지 않고, Runtime이 Tool을 등록할 때 연결하는 실행 정보다.

Tool Registry는 Model Adapter가 사용할 Tool Definition을 생성할 수 있어야 한다.

---

# 7. Tool Definition

플랫폼과 무관한 기본 Tool Definition은 개념적으로 다음 구조를 가진다.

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

Executor는 JSON Schema에 포함되지 않는다.

Executor는 각 Runtime에 존재하는 실제 Function Reference다.

---

# 8. Context Store

Context Store는 현재 Application의 상태 중 Agent에게 제공할 정보를 관리한다.

예:

```json
{
  "screen": "dispatch_detail",
  "dispatchId": "D-38291",
  "customerId": "C-1002"
}
```

Context는 Application이 직접 업데이트한다.

예:

```text
Application Navigation
        ↓
Context Update
        ↓
AgentTool Context Store
```

AgentTool이 UI Tree나 DOM을 자동으로 탐색하여 Context를 구성하는 것을 기본 전략으로 사용하지 않는다.

---

# 9. Context Scope

Context는 범위를 가질 수 있다.

예:

```text
Global Context

currentUser
organizationId
locale


Screen Context

screen
dispatchId


Temporary Context

selectedItems
draftId
```

개념적으로 다음 Scope를 고려한다.

```text
global

screen

session

temporary
```

초기 MVP에서는 Scope를 복잡하게 구현하지 않아도 된다.

다만 장기적인 확장을 위해 Context가 하나의 단일 Map에 강하게 결합되지 않도록 설계한다.

---

# 10. Model Adapter

Model Adapter는 AgentTool Runtime과 실제 Foundation Model API를 분리한다.

```text
Agent Runtime
      │
      ▼
ModelAdapter
      │
      ├── AppleFoundationModelAdapter
      ├── GeminiNanoAdapter
      ├── CloudModelAdapter
      └── CustomModelAdapter
```

Model Adapter의 책임:

```text
사용자 Prompt 전달

Context 전달

Tool Definition 전달

Model Response 수신

Tool Call 변환

Tool Result 전달

Final Response 생성
```

---

# 11. Model Adapter Interface

개념적인 Interface:

```text
ModelAdapter

isAvailable()

createSession()

send(
    userInput,
    context,
    tools
)

continueWithToolResult(
    toolResult
)

cancel()
```

실제 구현 언어와 API는 플랫폼별로 다를 수 있다.

중요한 점은 Public AgentTool Runtime이 Apple 또는 Google 타입을 직접 알지 않는 것이다.

---

# 12. iOS Architecture

iOS SDK는 Swift로 구현한다.

```text
iOS Application

      ↓

AgentTool iOS SDK

      ↓

AppleFoundationModelAdapter

      ↓

Foundation Models Framework

      ↓

SystemLanguageModel
```

Tool Calling 흐름:

```text
AgentTool Tool Definition

        ↓

Apple Tool Adapter

        ↓

Foundation Models Tool

        ↓

Model Tool Call

        ↓

AgentTool ToolCall

        ↓

Tool Executor
```

Apple Foundation Models API 타입은 Adapter 내부에만 존재한다.

---

# 13. Android Architecture

Android SDK는 Kotlin으로 구현한다.

```text
Android Application

      ↓

AgentTool Android SDK

      ↓

GeminiNanoAdapter

      ↓

Android ADK / ML Kit GenAI

      ↓

Gemini Nano
```

가능한 Android 구현은 두 가지다.

```text
Option A

AgentTool Runtime
      ↓
Android ADK
      ↓
Gemini Nano


Option B

AgentTool Runtime
      ↓
ML Kit GenAI Prompt API
      ↓
Custom Agent Loop
```

초기에는 Google 공식 Agent abstraction을 활용할 수 있다면 Option A를 우선 검토한다.

단, AgentTool Public API가 Android ADK에 종속되어서는 안 된다.

---

# 14. Flutter Architecture

Flutter는 Native Foundation Model API를 직접 구현하지 않는다.

Flutter SDK는 Android/iOS AgentTool SDK를 감싸는 Wrapper다.

```text
Flutter App

    ↓

agent_tool Flutter Package

    ↓

Platform Interface

 ┌──────────┴──────────┐
 ▼                     ▼
Android              iOS
Bridge               Bridge
 ▼                     ▼
AgentTool Android    AgentTool iOS
```

---

# 15. Flutter Tool Execution

중요한 문제는 실제 Application Domain Logic이 Dart에 존재할 수 있다는 점이다.

예:

```dart
Future<Dispatch> createDispatch(...) {
  return dispatchUseCase.create(...);
}
```

Native Agent가 Tool Call을 생성하면 Dart로 다시 전달해야 한다.

```text
Gemini Nano / Apple FM
        ↓
Native AgentTool SDK
        ↓
ToolCall
        ↓
Platform Channel
        ↓
Flutter Plugin
        ↓
Dart Tool Handler
        ↓
Application UseCase
```

결과는 다시 Native Runtime으로 전달한다.

```text
Dart Tool Result
        ↓
Flutter Plugin
        ↓
Platform Channel
        ↓
Native AgentTool SDK
        ↓
Model
```

따라서 Flutter Bridge는 단순한 호출 Wrapper가 아니라 양방향 Tool Execution Bridge다.

---

# 16. Flutter Bridge Protocol

초기 Flutter Bridge에서는 다음 Message Type을 고려한다.

```text
initialize

registerTool

unregisterTool

updateContext

sendMessage

toolCall

toolResult

confirmationRequest

confirmationResult

agentEvent

cancelSession
```

Platform Channel payload는 AgentTool Specification과 가능한 한 동일한 구조를 사용한다.

---

# 17. Web Architecture

Web SDK는 TypeScript 기반으로 구현한다.

```text
Web Application

      ↓

AgentTool Web

      ↓

Agent Runtime

      ↓

Model Adapter

   ┌──────┴────────┐
   ▼               ▼

Browser AI       Cloud AI
```

Web의 Tool Executor는 일반 JavaScript/TypeScript Function이다.

```typescript
agent.registerTool({
  name: "create_dispatch",

  execute: async (input) => {
    return dispatchService.create(input);
  }
});
```

Web에서도 DOM 조작이 아니라 Application Service 호출을 기본 원칙으로 한다.

---

# 18. Tool Call Lifecycle

Tool Call lifecycle:

```text
Model Output
    ↓
ToolCall Parse
    ↓
Tool Lookup
    ↓
Input Validation
    ↓
Policy Evaluation
    ↓
Confirmation Check
    ↓
Tool Execution
    ↓
Output Validation (if outputSchema exists)
    ↓
ToolResult
    ↓
Model
```

Output Validation은 `outputSchema`가 정의된 Tool의 성공 결과에만 적용된다. 검증 실패 결과는 성공 ToolResult로 Model에 전달하지 않고 AgentTool 오류로 정규화한다.

---

# 19. Tool Call Parsing

각 Foundation Model Provider는 서로 다른 Tool Call 표현을 사용할 수 있다.

예:

```text
Apple Tool Call

Google Function Call

Cloud Provider Tool Call
```

Adapter는 이를 공통 AgentTool ToolCall로 변환한다.

```json
{
  "id": "call_001",
  "toolName": "create_dispatch",
  "arguments": {
    "pickup": "평택",
    "destination": "부산"
  }
}
```

Agent Runtime은 이후 Provider별 차이를 알 필요가 없다.

---

# 20. Schema Validation

Model이 생성한 Tool Argument는 신뢰하지 않는다.

Tool 실행 전에 반드시 Schema Validation을 수행한다.

```text
Model Arguments

      ↓

JSON Schema Validator

      ↓

Valid?
```

Invalid인 경우 Tool Executor를 호출하지 않는다.

실패 결과:

```text
SCHEMA_VALIDATION_FAILED
```

---

# 21. Business Validation

JSON Schema Validation과 Business Validation은 서로 다르다.

예:

```text
cargoWeight = 5000
```

숫자 타입이라는 점에서는 Schema Validation을 통과할 수 있다.

하지만 차량 제한 때문에 업무적으로 잘못된 값일 수 있다.

따라서 최종 Business Validation은 Application Domain Logic의 책임이다.

```text
Schema Validation
      ↓
Tool Executor
      ↓
Domain Validation
```

AgentTool이 Application Business Rule을 대체하지 않는다.

---

# 22. Policy Engine

Policy Engine은 Tool 실행 가능 여부를 결정한다.

기본 Policy 후보:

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

실행:

```text
ToolCall
   ↓
Policy Engine
   ↓
Needs Confirmation?
```

---

# 23. Confirmation Manager

Confirmation Manager는 위험한 Tool의 최종 실행 전에 사용자 승인을 요청한다.

AgentTool이 UI 자체를 강제하지 않는다.

대신 Application에 Confirmation Request를 전달한다.

```text
AgentTool
    ↓
Confirmation Request
    ↓
Application UI
    ↓
User Decision
    ↓
Confirmation Result
```

이를 통해 각 앱이 자신만의 디자인 시스템을 사용할 수 있다.

---

# 24. Confirmation Request

개념적 구조:

```json
{
  "id": "confirm_001",
  "toolCallId": "call_001",
  "title": "배차를 등록할까요?",
  "summary": {
    "pickup": "평택센터",
    "destination": "부산센터",
    "vehicle": "5톤 윙바디"
  }
}
```

UI용 title/summary 생성 책임을 Model에게 전부 맡길지 Tool Metadata에서 제공할지는 이후 Specification에서 결정한다.

---

# 25. Tool Executor

Tool Executor는 실제 Application Function을 실행한다.

```text
ToolCall

↓

Tool Registry

↓

Executor

↓

Application Domain Function
```

예:

```text
create_dispatch

↓

DispatchUseCase.create()

↓

DispatchRepository

↓

API
```

AgentTool 자체가 외부 API Endpoint를 직접 구성해서 호출하는 것을 기본 방식으로 사용하지 않는다.

---

# 26. Multi-Tool Agent Loop

Multi-step Task는 다음 loop를 가진다.

```text
User Input

↓

Model

↓

ToolCall A

↓

Execute A

↓

ToolResult A

↓

Model

↓

ToolCall B

↓

Execute B

↓

ToolResult B

↓

Model

↓

Final Response
```

AgentTool Runtime은 Session 단위로 이 loop를 관리한다.

---

# 27. Maximum Tool Turns

무한 Tool Call Loop를 방지해야 한다.

기본적으로 Session마다 최대 Tool Turn을 설정할 수 있어야 한다.

개념:

```text
maxToolTurns = 8
```

한도를 초과하면:

```text
MAX_TOOL_TURNS_EXCEEDED
```

오류로 종료할 수 있다.

---

# 28. Cancellation

사용자는 실행 중인 Agent Session을 취소할 수 있어야 한다.

```text
User
 ↓
Cancel
 ↓
Agent Session
 ↓
Model Cancel
 ↓
Pending Tool Cancel
```

이미 완료된 Side Effect는 자동 Rollback하지 않는다.

Rollback/Undo는 Tool별 별도 Capability로 설계한다.

---

# 29. Timeout

다음 단계에는 Timeout 정책이 필요할 수 있다.

```text
Model Invocation

Tool Execution

Confirmation Wait
```

Timeout 값은 SDK 기본값을 제공하되 Application에서 조정할 수 있도록 한다.

---

# 30. Error Architecture

Provider-specific Error는 공통 AgentTool Error로 변환한다.

```text
Apple Error
      \
       → Error Mapper → AgentToolError
      /
Google Error
```

기본 Error Code 후보:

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

# 31. Observability Architecture

Runtime은 내부 이벤트를 발생시킨다.

```text
Agent Runtime
      ↓
Event Bus
      ↓
Application Observer
```

직렬화되는 AgentEvent value 후보:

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

Application은 이를 UI, Logging, Analytics 등에 사용할 수 있다.

---

# 32. Privacy Architecture

AgentTool은 Application 상태를 자동 수집하지 않는다.

Application이 명시적으로 등록한 Context만 Model에 전달한다.

```text
Application
    ↓
Explicit Context
    ↓
AgentTool
    ↓
Model
```

Cloud Adapter 사용 시에는 Context가 외부 서버로 전송될 수 있으므로 Application이 이를 인지하고 제어할 수 있어야 한다.

---

# 33. Model Routing

장기적으로 Model Router를 지원할 수 있다.

```text
AgentTool
    ↓
Model Router
    ↓
System Model available?
    │
    ├── Yes → System Model
    │
    └── No
         ↓
    Local Model available?
         │
         ├── Yes → Local Model
         │
         └── No → Cloud Model
```

초기 MVP에서는 자동 Routing을 구현하지 않아도 된다.

다만 Architecture는 단일 Model Adapter에 강하게 결합되지 않아야 한다.

---

# 34. MCP Compatibility Architecture

AgentTool Tool Registry는 장기적으로 MCP Export가 가능하도록 설계한다.

```text
Application Tool

        ↓

AgentTool Tool Registry

       / \

      /   \

     ▼     ▼

Embedded   MCP
Agent      Export
```

하나의 Tool Definition을 두 Runtime에서 재사용한다.

AgentTool 내부 실행은 In-process를 기본으로 한다.

MCP 호환성을 이유로 Application 내부에서 불필요하게 Network/stdio Server를 생성하지 않는다.

---

# 35. Specification Architecture

Source of Truth:

```text
spec/

├── docs/
│   ├── tool.md
│   ├── context.md
│   ├── tool-call.md
│   ├── tool-result.md
│   └── policy.md
│
├── schemas/
│   ├── tool.schema.json
│   ├── context.schema.json
│   ├── tool-call.schema.json
│   └── tool-result.schema.json
│
└── examples/
```

각 SDK의 Model Type은 Specification을 구현한다.

---

# 36. Monorepo Architecture

Repository의 목표 구조:

```text
agent-tool/

├── AGENTS.md
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── TECH_STACK.md
│   ├── ROADMAP.md
│   └── RESEARCH.md
│
├── spec/
│   ├── docs/
│   ├── schemas/
│   └── examples/
│
├── sdk/
│   ├── android/
│   ├── ios/
│   ├── flutter/
│   └── web/
│
├── examples/
│   ├── android/
│   ├── ios/
│   ├── flutter/
│   └── web/
│
├── conformance/
│
├── scripts/
│
└── tooling/
```

---

# 37. Build Architecture

각 플랫폼은 자체 공식 Build System을 유지한다.

```text
Android
→ Gradle

iOS
→ Swift Package Manager

Flutter
→ pub / Melos

Web
→ pnpm
```

Root build system 하나로 모든 플랫폼을 억지로 통합하지 않는다.

---

# 38. CI Architecture

변경 Path에 따라 필요한 CI만 실행할 수 있다.

예:

```text
sdk/android/**
→ Android CI

sdk/ios/**
→ iOS CI

sdk/flutter/**
→ Flutter CI

sdk/web/**
→ Web CI
```

Specification 변경:

```text
spec/**
     ↓
Android CI
iOS CI
Flutter CI
Web CI
Conformance CI
```

전체 SDK가 동일한 Contract를 유지하는지 검증한다.

---

# 39. Conformance Tests

공통 테스트 데이터를 사용한다.

예:

```json
{
  "tool": {
    "name": "create_dispatch"
  },
  "arguments": {
    "pickup": "서울",
    "destination": "부산"
  }
}
```

모든 Platform에서 다음 Semantic이 동일해야 한다.

```text
Validation Result

Policy Result

Confirmation Requirement

ToolResult

Error Code
```

Platform-specific implementation 차이는 허용하지만 외부 Semantic은 동일해야 한다.

---

# 40. PoC Architecture

첫 번째 PoC는 가능한 한 작게 만든다.

```text
iOS Demo App

      ↓

AgentTool Runtime

      ↓

Apple Foundation Models

      ↓

Mock TMS Tools
```

Tool 예:

```text
resolve_location

validate_dispatch

create_dispatch
```

Mock Repository 사용:

```text
create_dispatch

↓

MockDispatchRepository

↓

Fake Dispatch Result
```

PoC 목적은 Backend 구현이 아니라 Tool Calling Architecture 검증이다.

---

# 41. Android PoC Architecture

두 번째 PoC:

```text
Android Demo App

      ↓

AgentTool Runtime

      ↓

Gemini Nano Adapter

      ↓

Mock TMS Tools
```

동일한 Scenario를 iOS와 Android에서 실행한다.

이를 통해 Specification의 플랫폼 독립성을 검증한다.

---

# 42. Public API Design Principle

Public API는 다음 기준을 따른다.

### 플랫폼 Provider 타입을 노출하지 않는다

Bad:

```text
GoogleTool
AppleTool
```

Good:

```text
AgentToolDefinition
```

### 특정 Architecture를 강제하지 않는다

사용자가 다음 중 어떤 구조를 사용하더라도 적용 가능해야 한다.

```text
MVC
MVVM
Clean Architecture
Redux
Bloc
etc.
```

### 작은 API Surface

초기에는 가능한 한 적은 Public Concept을 유지한다.

핵심 후보:

```text
Agent

Tool

Context

Policy

ToolResult

AgentEvent

ModelAdapter
```

---

# 43. Dependency Direction

핵심 Dependency 방향:

```text
Application
    ↓
AgentTool Public API
    ↓
AgentTool Runtime
    ↓
Platform Adapter
    ↓
AI Provider API
```

반대로 Provider API가 AgentTool Public API를 침범하지 않도록 한다.

---

# 44. Proposed Internal Modules

iOS/Android SDK 모두 유사한 내부 Module 구조를 유지하는 것을 고려한다.

```text
core

model

tool

context

policy

confirmation

execution

observability

provider
```

예:

```text
sdk/android/

├── core/
├── model/
├── tool/
├── context/
├── policy/
├── confirmation/
├── execution/
├── observability/
└── provider/
    └── gemini/
```

iOS:

```text
sdk/ios/

Sources/AgentTool/

├── Core/
├── Model/
├── Tool/
├── Context/
├── Policy/
├── Confirmation/
├── Execution/
├── Observability/
└── Provider/
    └── AppleFoundationModels/
```

실제 디렉터리 구조는 각 플랫폼 관례에 맞춰 조정한다.

---

# 45. Architecture Decisions Pending

현재 결정되지 않은 항목:

```text
Tool Definition의 최종 JSON Schema

Context Scope 구조

Tool Annotation 표준

Confirmation Summary 생성 방식

Session Persistence 여부

Model Router 구현 시점

Android ADK 사용 범위

Gemini Nano 직접 Agent Loop 필요 여부

Apple Tool Adapter 구현 방식

Flutter Platform Channel vs Pigeon

Web Built-in AI 전략

MCP Export 구현 방식
```

이 항목들은 PoC와 Specification 설계 후 ADR로 확정한다.

---

# 46. Architectural Risks

## Platform AI API Instability

Android GenAI 및 ADK API가 변경될 가능성이 있다.

대응:

```text
Provider Adapter Layer
```

로 격리한다.

---

## Model Behavior Difference

Apple과 Gemini Nano의 Tool Calling 정확도와 동작이 다를 수 있다.

대응:

```text
Conformance Test
+
Shared Prompt/Tool Guidelines
+
Provider-specific Adapter Optimization
```

---

## Tool Hallucination

Model이 존재하지 않는 Tool을 호출할 수 있다.

대응:

```text
Tool Registry Lookup
+
Reject Unknown Tool
```

---

## Invalid Arguments

Model이 잘못된 Parameter를 생성할 수 있다.

대응:

```text
JSON Schema Validation
+
Application Business Validation
```

---

## Dangerous Side Effects

잘못된 Tool Call이 실제 업무 변경으로 이어질 수 있다.

대응:

```text
Policy
+
Confirmation
+
Explicit Tool Registration
```

---

# 47. Final Architecture Summary

AgentTool의 핵심 Architecture는 다음과 같다.

```text
                   User

                    ↓

             Existing App

                    ↓

              AgentTool

       ┌────────────┼─────────────┐
       │            │             │
       ▼            ▼             ▼

   Context       Tool Registry   Policy

       │            │             │
       └────────────┼─────────────┘
                    ▼

               Agent Runtime

                    ↓

               Model Adapter

         ┌──────────┼──────────┐
         ▼          ▼          ▼

      Apple FM   Gemini Nano   Cloud

                    ↓

                Tool Call

                    ↓

               Validation

                    ↓

              Confirmation

                    ↓

             Tool Executor

                    ↓

        Existing Domain Logic
```

이 구조에서 가장 중요한 점은 다음과 같다.

> Foundation Model은 Tool을 선택하고 Parameter를 생성한다.

> AgentTool Runtime은 그 결과를 검증하고 안전하게 실행한다.

> 실제 Business Logic의 최종 책임은 Application에 있다.

AgentTool은 AI가 Application을 대신 소유하는 Framework가 아니라, Application이 자신의 Capability를 AI에게 안전하게 제공할 수 있도록 하는 실행 계층이다.
