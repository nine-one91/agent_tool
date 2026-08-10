# AgentTool

AgentTool은 기존 Web/Mobile Application의 기능을 AI Agent가 실행 가능한 **Tool**로 노출하고, 사용자가 기존 앱/웹을 떠나지 않고 자연어를 통해 Application의 기능을 실행할 수 있도록 하는 오픈소스 SDK 프로젝트다.

---

## 1. Product Vision

> Turn existing applications into Agent-Native Applications.

현재 AI Agent 생태계는 일반적으로 다음과 같은 사용자 경험을 가진다.

```text
User
 ↓
AI Application
(Claude / ChatGPT / Gemini)
 ↓
MCP / Tool
 ↓
External Service
```

AgentTool은 반대 방향으로 접근한다.

```text
User
 ↓
Existing Application
 ↓
Embedded AI Agent
 ↓
AgentTool
 ↓
Application Capability
```

사용자가 AI Application으로 이동하는 것이 아니라 **AI Agent를 기존 Application 내부에 삽입한다.**

최종 사용자는 자신이 기존에 사용하던 앱 또는 웹사이트에서 자연어 또는 음성을 이용해 작업을 수행할 수 있어야 한다.

---

## 2. Core Principle

AgentTool의 가장 중요한 원칙은 다음과 같다.

> AI는 UI를 조작하지 않는다. Application이 명시적으로 제공한 Tool을 실행한다.

다음과 같은 UI Automation 방식은 AgentTool의 핵심 실행 방식이 아니다.

```text
AI
 ↓
Screenshot / DOM / Widget Tree 분석
 ↓
Button 탐색
 ↓
Click
 ↓
화면 전환
```

AgentTool은 다음 방식을 사용한다.

```text
AI
 ↓
Tool Selection
 ↓
Application Capability
 ↓
UseCase / Service
 ↓
Business Logic
```

예를 들어 사용자가:

> "이 상품 주문해줘."

라고 요청했을 때 AI가 `주문하기` 버튼을 찾아 클릭하는 것이 아니다.

대신 Application이 제공한:

```text
add_to_cart
prepare_order
create_order
```

등의 Tool을 호출한다.

UI의 이름, 위치, 디자인, Framework가 변경되더라도 Tool의 Semantic Contract가 유지되는 한 Agent 동작에는 영향을 주지 않는 것을 목표로 한다.

---

## 3. AgentTool Is Not

AgentTool은 다음을 목표로 하지 않는다.

### Browser Automation Framework가 아니다

DOM을 분석하여 웹사이트의 버튼을 클릭하는 것이 핵심 기능이 아니다.

### Mobile UI Automation Framework가 아니다

Accessibility Tree 또는 Widget Tree를 탐색하여 화면을 조작하는 것이 핵심 기능이 아니다.

### Foundation Model이 아니다

자체 LLM을 개발하거나 학습하는 프로젝트가 아니다.

### 범용 AI Assistant가 아니다

ChatGPT 또는 Claude와 같은 독립적인 AI Application을 만드는 프로젝트가 아니다.

### 특정 AI Provider용 SDK가 아니다

Apple, Google 또는 특정 Cloud LLM에 종속되지 않는 구조를 지향한다.

---

## 4. Core Concepts

AgentTool의 핵심 개념은 다음과 같다.

### Tool

Application이 AI Agent에게 제공하는 실행 가능한 기능.

예:

```text
search_order
create_order
cancel_order

search_dispatch
create_dispatch
cancel_dispatch

calculate_fare
resolve_address
```

### Context

현재 사용자가 Application에서 보고 있거나 선택한 상태.

예:

```text
currentScreen
currentOrderId
currentDispatchId
selectedCustomerId
selectedItems
currentFilters
```

Context를 통해 다음과 같은 표현을 이해할 수 있다.

```text
"이 주문 취소해줘."

"지금 보고 있는 상품 주문해줘."

"여기서 부산으로 배차 잡아줘."
```

### Tool Call

AI Agent가 특정 Tool의 실행을 요청한 상태.

```text
id
toolName
arguments
```

### Tool Result

Tool 실행 결과.

```text
toolCallId
status
content
error
```

### Policy

Tool 실행에 적용되는 안전 정책.

```text
riskLevel
confirmation
permission
```

---

## 5. Safety Principle

AI가 실제 Application 기능을 실행하기 때문에 모든 Tool을 동일하게 취급해서는 안 된다.

Tool은 위험 수준을 가질 수 있다.

```text
LOW

검색
조회
필터링


MEDIUM

장바구니 추가
찜
일반 설정 변경


HIGH

주문
결제
배차 생성
배차 취소
계정 삭제
금전 관련 작업
```

Side Effect가 크거나 되돌리기 어려운 작업은 사용자 Confirmation을 지원해야 한다.

```text
User

"이 배차 취소해줘."

        ↓

Agent

        ↓

prepare_cancel_dispatch

        ↓

Confirmation

"배차 #38291을 취소하시겠습니까?"

        ↓

User Approval

        ↓

cancel_dispatch
```

AI의 판단만으로 중요한 Side Effect가 발생하지 않도록 설계한다.

---

## 6. On-Device First

AgentTool의 기본 AI 전략은 **On-device First**다.

가능한 경우 OS가 제공하는 On-device Foundation Model을 우선 사용한다.

```text
1. System On-device Model

        ↓ unavailable

2. Optional Local Model

        ↓ unavailable

3. Optional Cloud Model
```

플랫폼별 주요 System Model 후보:

```text
iOS
→ Apple Foundation Models

Android
→ Gemini Nano
```

On-device 사용의 주요 목적:

- 사용자 데이터 보호
- 낮은 latency
- 네트워크 의존성 감소
- Cloud inference 비용 감소
- Application Context 외부 전송 최소화

그러나 AgentTool SDK 전체가 On-device Model에 종속되어서는 안 된다.

---

## 7. Model Independence

Agent Runtime과 Foundation Model을 분리한다.

```text
Agent Runtime
      │
      ▼
Model Adapter
      │
 ┌────┼──────────────┐
 ▼    ▼              ▼

Apple  Gemini       Cloud
FM     Nano         LLM
```

플랫폼 또는 모델 API 변경이 AgentTool의 Public API에 직접 노출되지 않도록 한다.

Bad:

```text
AgentTool API
    ↓
GoogleAdkTool
```

Good:

```text
AgentTool Tool
    ↓
Android Adapter
    ↓
Google ADK
```

---

## 8. Platform Strategy

장기적으로 다음 플랫폼을 지원한다.

### Android

- Kotlin 기반 Native SDK
- Gemini Nano
- Android ADK / ML Kit GenAI Adapter

### iOS

- Swift 기반 Native SDK
- Apple Foundation Models Adapter

### Flutter

Flutter는 별도의 Foundation Model 구현을 가지지 않는다.

Native SDK를 사용하는 공식 Wrapper Plugin을 제공한다.

```text
Flutter
   ↓
AgentTool Flutter
   ↓
Platform Bridge
   ↓
┌─────────┬─────────┐
Android   │   iOS
SDK       │   SDK
```

Flutter Application의 Tool Handler가 Dart에 존재할 수 있으므로 Native ↔ Dart 양방향 Tool Execution Bridge를 지원해야 한다.

### Web

장기적으로 JavaScript / TypeScript SDK를 제공한다.

```text
Web Application
      ↓
AgentTool Web SDK
      ↓
Embedded Agent
      ↓
Application Service
```

Web에서도 DOM Automation보다 Application Capability 호출을 우선한다.

---

## 9. Common Specification

Android, iOS, Flutter, Web 구현체는 서로 다른 언어와 Runtime을 사용한다.

따라서 특정 플랫폼 구현을 프로젝트의 기준으로 삼지 않는다.

AgentTool의 Source of Truth는 **AgentTool Specification**이다.

Specification은 최소 다음 개념을 정의한다.

```text
Tool
Context
ToolCall
ToolResult
Policy
Confirmation
```

Specification은 다음 형태로 관리한다.

```text
Markdown Specification
+
JSON Schema
```

예:

```text
spec/

├── docs/
│   ├── tool.md
│   ├── context.md
│   ├── tool-call.md
│   ├── tool-result.md
│   └── policy.md
│
└── schemas/
    ├── tool.schema.json
    ├── context.schema.json
    ├── tool-call.schema.json
    └── tool-result.schema.json
```

각 SDK는 이 Specification을 해당 플랫폼 언어로 구현한다.

---

## 10. MCP Compatibility

AgentTool은 MCP에서 사용하는 Tool 개념과 가능한 한 호환 가능한 방향으로 설계한다.

새로운 Tool Protocol을 불필요하게 발명하지 않는다.

가능한 경우:

```text
MCP Tool
+
AgentTool Extensions
```

방식을 우선 검토한다.

AgentTool 고유 Extension 후보:

```text
riskLevel
confirmation
permission
context
```

장기적으로 하나의 Tool Definition을 다음 두 환경에서 사용할 수 있는 것을 목표로 한다.

```text
                  Tool Registry

                 /             \

                ▼               ▼

        Embedded Agent       MCP Server

                │               │
                ▼               ▼

           App User       External Agent
                          Claude / Codex
                          etc.
```

MCP 호환성을 위해 AgentTool 내부 구현을 반드시 MCP Client/Server 구조로 만들 필요는 없다.

Application 내부에서는 In-process Tool Registry를 사용할 수 있다.

---

## 11. Architecture Principle

AgentTool의 기본 계층은 다음과 같다.

```text
Application

View / UI
    │
    ▼
UseCase / Service
    ▲
    │
 ┌──┴───────────┐
 │              │
UI Action    Agent Tool
                ▲
                │
        AgentTool Runtime
                ▲
                │
           Model Adapter
                ▲
                │
        Foundation Model
```

UI와 AI는 동일한 Application Domain Logic을 호출한다.

AI 전용 비즈니스 로직을 별도로 복제하지 않는다.

---

## 12. Tool Registration

SDK 도입 개발자가 기존 Domain Function을 최소한의 코드로 Tool로 노출할 수 있도록 한다.

목표 Developer Experience:

```text
@AgentTool(
  description = "신규 배차를 생성합니다.",
  confirmation = REQUIRED
)
createDispatch(...)
```

실제 Annotation/Macro/Decorator API는 플랫폼별 구현 단계에서 결정한다.

지원 후보:

```text
Kotlin
→ Annotation / KSP

Swift
→ Macro

Dart
→ Annotation / Code Generation

TypeScript
→ Function Registration / Decorator
```

Developer Experience를 위해 특정 언어 기능 때문에 Specification 자체가 변경되어서는 안 된다.

---

## 13. Tool Execution Lifecycle

기본 Tool 실행 흐름은 다음을 따른다.

```text
User Input
    ↓
Model
    ↓
Tool Selection
    ↓
Argument Generation
    ↓
Schema Validation
    ↓
Policy Evaluation
    ↓
Confirmation
(if required)
    ↓
Tool Execution
    ↓
Tool Result
    ↓
Model
    ↓
Final Response
```

Schema Validation 또는 Policy Evaluation에 실패한 Tool은 실행하지 않는다.

---

## 14. Multi-Tool Execution

Agent는 하나의 사용자 요청을 처리하기 위해 여러 Tool을 순차적으로 호출할 수 있다.

예:

```text
User

"내일 오전 10시에 평택에서 부산까지
5톤 윙바디로 배차해줘."

↓

resolve_address

↓

get_vehicle_types

↓

validate_dispatch

↓

prepare_dispatch

↓

Confirmation

↓

create_dispatch
```

Agent Runtime은 Tool Result를 다음 Model Turn에 전달하여 다음 Tool 실행 여부를 판단할 수 있어야 한다.

---

## 15. Context Principle

AI가 Application 상태를 임의로 탐색하는 방식보다 Application이 필요한 Context를 명시적으로 제공하는 방식을 우선한다.

예:

```text
Context

screen = dispatch_detail
dispatchId = 38291
```

사용자:

```text
"이 배차 취소해줘."
```

Agent는 Context를 이용하여 `dispatchId`를 해결할 수 있다.

Context에는 필요한 최소한의 데이터만 제공한다.

개인정보 또는 민감정보를 불필요하게 Model Context에 포함하지 않는다.

---

## 16. Observability

AgentTool은 Tool 실행 과정을 추적할 수 있어야 한다.

```text
Session Started

User Request

Model Response

Tool Selected

Tool Arguments

Validation Result

Confirmation Result

Tool Execution

Tool Result

Agent Completed

Agent Failed
```

Observability 기능이 사용자의 민감 데이터를 무조건 저장하는 구조가 되어서는 안 된다.

Logging/Telemetry는 비활성화 또는 Masking 가능해야 한다.

---

## 17. Error Handling

모든 플랫폼에서 가능한 한 동일한 Error Semantic을 제공한다.

```text
MODEL_UNAVAILABLE

TOOL_NOT_FOUND

INVALID_ARGUMENTS

SCHEMA_VALIDATION_FAILED

PERMISSION_DENIED

CONFIRMATION_REJECTED

TOOL_EXECUTION_FAILED

MODEL_EXECUTION_FAILED

TIMEOUT
```

플랫폼별 Native Error를 그대로 Public API로 노출하지 않는다.

필요한 경우 Native Error는 AgentTool Error로 Mapping한다.

---

## 18. Repository Strategy

AgentTool은 Monorepo로 관리한다.

```text
agent-tool/

├── AGENTS.md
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
├── docs/
│
└── scripts/
```

각 플랫폼은 자신의 공식 빌드 시스템을 사용한다.

```text
Android
→ Gradle

iOS
→ Swift Package Manager

Flutter
→ pub / Melos

Web
→ npm / pnpm
```

모노레포를 위해 플랫폼 빌드 시스템을 억지로 하나로 통합하지 않는다.

---

## 19. Conformance

플랫폼별 SDK가 동일한 Specification을 준수하는지 검증할 수 있어야 한다.

공통 Test Case를 정의한다.

Android/iOS/Web/Flutter에서 최소 다음 결과가 동일해야 한다.

```text
Schema Validation

Policy Evaluation

Confirmation Requirement

ToolResult Semantic

Error Semantic
```

---

## 20. Initial Development Strategy

초기 개발 단계에서는 모든 플랫폼을 동시에 구현하지 않는다.

우선순위:

```text
1. AgentTool Specification 초안

2. iOS On-device Tool Calling PoC

3. Android On-device Tool Calling PoC

4. Native SDK Public API 정리

5. Flutter Wrapper

6. Web SDK
```

PoC 단계에서는 Architecture의 완벽함보다 다음 핵심 가설 검증을 우선한다.

> 사용자의 자연어 요청을 On-device Foundation Model이 이해하고, Application이 등록한 Tool을 선택하여 실제 Domain Function을 안정적으로 실행할 수 있는가?

---

## 21. Initial Demo Domain

초기 Demo는 물류/TMS Domain을 우선 고려한다.

예시 Tool:

```text
resolve_location

get_vehicle_types

validate_dispatch

prepare_dispatch

create_dispatch

get_dispatch

cancel_dispatch
```

대표 Scenario:

```text
User

"내일 오전 10시에 평택센터에서 부산센터까지
파렛트 8개를 5톤 윙바디로 배차해줘."

↓

AgentTool

↓

resolve_location

↓

validate_dispatch

↓

prepare_dispatch

↓

User Confirmation

↓

create_dispatch
```

실제 서버 대신 Mock Repository/API를 사용해도 된다.

PoC의 목적은 물류 서비스를 구현하는 것이 아니라 AgentTool Runtime을 검증하는 것이다.

---

## 22. Coding Principles

새로운 기능을 구현할 때 다음 원칙을 따른다.

1. 특정 AI Provider API를 Public API에 직접 노출하지 않는다.
2. 플랫폼 고유 구현보다 AgentTool Specification을 우선한다.
3. UI Automation에 의존하지 않는다.
4. Application의 기존 Domain Logic을 재사용한다.
5. Tool Input은 실행 전에 Validation한다.
6. 위험한 Side Effect는 Confirmation을 지원한다.
7. Model이 생성한 데이터를 신뢰하지 않는다.
8. Tool Executor가 최종 Business Validation 책임을 가진다.
9. On-device를 우선하되 Cloud fallback 가능성을 차단하지 않는다.
10. SDK 도입 개발자의 코드 변경을 최소화한다.

---

## 23. AI Coding Agent Instructions

이 Repository를 수정하는 AI Coding Agent는 작업 전에 다음을 확인한다.

```text
AGENTS.md
↓
관련 docs/
↓
관련 spec/
↓
해당 Platform SDK
```

Specification과 구현이 충돌할 경우 임의로 Specification을 변경하지 않는다.

먼저 충돌을 명시하고 변경이 필요한 이유를 설명한다.

Platform SDK를 수정할 때 다른 플랫폼과의 Semantic Compatibility를 고려한다.

새로운 Public Concept을 추가할 경우 다음을 확인한다.

```text
Android에서 표현 가능한가?

iOS에서 표현 가능한가?

Web에서 표현 가능한가?

Flutter Bridge를 통해 표현 가능한가?

JSON Schema로 표현 가능한가?
```

특정 플랫폼에서만 필요한 기능은 Platform Extension으로 분리하는 것을 우선 검토한다.

---

## 24. Current Project Status

현재 프로젝트는 **기획 및 기술 검증 단계**다.

아직 Public API 및 Specification은 확정되지 않았다.

따라서 초기 구현에서 중요한 것은 빠르게 코드를 작성하는 것이 아니라:

```text
Specification
      ↓
PoC
      ↓
Validation
      ↓
API Design
      ↓
SDK Implementation
```

순서를 유지하는 것이다.

현재 문서의 내용 역시 MVP 개발 과정에서 변경될 수 있다.

다만 다음 핵심 원칙은 특별한 Architecture Decision 없이 변경하지 않는다.

- UI Automation이 아닌 Tool Calling
- 기존 Application 내부에서 Agent 실행
- Platform-independent Specification
- Model-independent Architecture
- On-device First
- Explicit Tool Registration
- Safety / Confirmation
- Android/iOS Native SDK + Cross-platform Wrapper
- 장기적인 Web 지원
- MCP Compatibility 고려
