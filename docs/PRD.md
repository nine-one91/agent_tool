# AgentTool — Product Requirements Document

> Status: Draft  
> Version: 0.1.0  
> Product: AgentTool  
> Type: Open Source SDK / Agent Infrastructure

---

# 1. Overview

AgentTool은 기존 Web/Mobile Application의 기능을 AI Agent가 실행 가능한 **Tool**로 노출하고, 사용자가 기존 앱이나 웹사이트를 떠나지 않고 자연어를 통해 Application의 기능을 실행할 수 있도록 하는 SDK다.

AgentTool의 핵심 목표는 새로운 AI Application을 만드는 것이 아니다.

기존 Application 자체를 **Agent-Native Application**으로 확장하는 것이 목적이다.

기존 AI Agent 사용 방식:

```text
User
 ↓
ChatGPT / Claude / Gemini
 ↓
MCP / Tool Calling
 ↓
External Service
```

AgentTool이 목표로 하는 방식:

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

사용자는 자신이 원래 사용하던 Application 안에서 AI에게 작업을 요청한다.

---

# 2. Problem

## 2.1 Application UX Complexity

현대의 Application, 특히 업무용 시스템은 하나의 작업을 수행하기 위해 여러 화면과 입력 단계를 요구한다.

예를 들어 TMS에서 배차를 등록하려면 다음과 같은 과정을 거칠 수 있다.

```text
배차 관리
 ↓
신규 배차
 ↓
상차지 검색
 ↓
하차지 검색
 ↓
상차 시간 입력
 ↓
화물 정보 입력
 ↓
차량 종류 선택
 ↓
운임 입력
 ↓
검증
 ↓
배차 등록
```

사용자는 Application의 UI와 업무 프로세스를 이해해야 한다.

AgentTool을 적용하면 사용자는 자연어로 동일한 작업을 요청할 수 있다.

```text
"내일 오전 10시에 평택센터에서 부산센터까지
파렛트 8개를 5톤 윙바디로 배차해줘."
```

Agent는 해당 요청을 이해하고 Application이 제공하는 Tool을 이용하여 작업을 수행한다.

---

# 3. Context Switching Problem

기존 MCP/Agent 기반 시스템은 AI Application을 중심으로 동작하는 경우가 많다.

예:

```text
TMS 사용

↓

ChatGPT / Claude로 이동

↓

"이 주문 배차해줘"

↓

MCP

↓

TMS API
```

이 방식에서는 사용자가 기존 업무 Application과 AI Application 사이를 이동해야 한다.

AgentTool은 AI를 Application 내부로 가져온다.

```text
┌───────────────────────────────┐
│             TMS               │
│                               │
│ Existing UI                   │
│                               │
│                  ┌──────────┐ │
│                  │ AI Agent │ │
│                  └────┬─────┘ │
│                       │       │
│                 AgentTool     │
│                       │       │
│                 TMS Service   │
│                               │
└───────────────────────────────┘
```

사용자는 현재 작업 Context를 유지한 상태에서 AI에게 작업을 요청할 수 있다.

---

# 4. Product Vision

> Turn existing applications into Agent-Native Applications.

AgentTool은 기존 Application에 새로운 Interaction Layer를 추가한다.

기존:

```text
User
 ↓
UI
 ↓
Business Logic
```

AgentTool 적용:

```text
             User
              │
       ┌──────┴──────┐
       ▼             ▼
       UI        Natural Language
       │             │
       │         AI Agent
       │             │
       │         AgentTool
       │             │
       └──────┬──────┘
              ▼
       Business Logic
```

UI와 AI는 동일한 Business Logic을 사용한다.

---

# 5. Product Principles

AgentTool은 다음 원칙을 따른다.

## 5.1 Tool First

AI가 Application UI를 직접 조작하는 것이 아니라 Application이 제공한 Tool을 실행한다.

Bad:

```text
AI
 ↓
Find Button
 ↓
Click
 ↓
Navigate
 ↓
Find Button
 ↓
Click
```

Good:

```text
AI
 ↓
create_dispatch(...)
 ↓
Application Domain Logic
```

---

## 5.2 Application Controlled

AI가 Application의 모든 기능에 임의로 접근할 수 없어야 한다.

Application 개발자가 명시적으로 등록한 Tool만 사용할 수 있다.

```text
Application

register(search_order)
register(create_dispatch)
register(cancel_dispatch)
```

Agent는 등록되지 않은 기능을 실행할 수 없다.

---

## 5.3 On-Device First

가능한 경우 OS가 제공하는 On-device Foundation Model을 우선 사용한다.

```text
iOS
→ Apple Foundation Models

Android
→ Gemini Nano
```

On-device 사용이 불가능한 경우에 대비하여 Model Adapter 구조를 사용한다.

```text
System Model
     ↓ unavailable

Optional Local Model
     ↓ unavailable

Optional Cloud Model
```

Cloud fallback 사용 여부는 SDK 도입 Application이 결정할 수 있어야 한다.

---

## 5.4 Model Independent

AgentTool Public API는 특정 Foundation Model 또는 AI Provider에 종속되지 않는다.

```text
AgentTool
    ↓
Model Adapter
    ↓
┌────────────┬─────────────┬─────────────┐
Apple FM     Gemini Nano   Cloud Model
```

---

## 5.5 Safe by Default

Agent가 실제 Application 기능을 실행하기 때문에 Side Effect가 있는 Tool은 안전하게 처리해야 한다.

AgentTool은 다음 개념을 지원한다.

```text
Schema Validation
Permission
Risk Level
Confirmation
Execution Result
```

---

## 5.6 Existing Architecture Friendly

Application의 기존 Architecture를 최대한 그대로 사용할 수 있어야 한다.

예:

```text
UI
 ↓
DispatchUseCase
 ↓
DispatchRepository
```

AgentTool 적용 후:

```text
UI ─────────────┐
                ▼
         DispatchUseCase
                ▲
                │
AgentTool ──────┘
```

Agent용 Business Logic을 별도로 복제하지 않는다.

---

# 6. Target Users

AgentTool에는 두 종류의 사용자가 존재한다.

## 6.1 SDK Consumer

AgentTool을 자신의 Application에 적용하는 개발자 또는 개발 조직.

주요 대상:

- Android Developer
- iOS Developer
- Flutter Developer
- Web Developer
- SaaS Development Team
- Enterprise Application Team

SDK Consumer의 목표:

> 기존 Application 기능을 최소한의 코드 변경으로 AI Agent가 사용할 수 있도록 만들고 싶다.

---

## 6.2 End User

AgentTool이 적용된 Application을 사용하는 최종 사용자.

예:

- 물류 배차 담당자
- 기사
- 물류센터 운영자
- 쇼핑몰 사용자
- ERP 사용자
- CRM 영업 담당자
- 관리자 시스템 운영자

End User는 AgentTool 또는 MCP에 대한 지식을 가질 필요가 없다.

---

# 7. Core Use Cases

## 7.1 Tool Execution

사용자:

```text
"서울에서 부산으로 배차 만들어줘."
```

Agent:

```text
create_dispatch(
    pickup = "서울",
    destination = "부산"
)
```

Application의 실제 Domain Logic이 실행된다.

---

# 8. Context-Aware Execution

사용자가 특정 배차 상세 화면을 보고 있다.

Application Context:

```json
{
  "screen": "dispatch_detail",
  "dispatchId": "38291"
}
```

사용자:

```text
"이 배차 취소해줘."
```

Agent는 Context를 이용한다.

```text
cancel_dispatch(
    dispatchId = 38291
)
```

사용자가 배차번호를 다시 말할 필요가 없다.

---

# 9. Multi-Tool Execution

하나의 사용자 요청을 완료하기 위해 여러 Tool이 필요할 수 있다.

사용자:

```text
"내일 오전 10시에 평택센터에서 부산센터까지
파렛트 8개를 5톤 윙바디로 배차해줘."
```

실행 예:

```text
resolve_location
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

AgentTool은 이러한 Multi-step Tool Calling을 지원해야 한다.

---

# 10. Tool

Tool은 Application이 Agent에게 제공하는 실행 가능한 Capability다.

Tool Definition의 필수 필드는 다음과 같다.

```text
name
description
inputSchema
```

선택 필드는 다음과 같다.

```text
outputSchema
policy
metadata
```

Runtime registration은 다음 정보를 가진다.

```text
executor
```

`executor`는 JSON Tool Definition에 포함되지 않으며, Application이 Runtime에 Tool을 등록할 때 연결한다.

개념적 예:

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
  }
}
```

---

# 11. Tool Registry

Application은 사용할 수 있는 Tool을 AgentTool에 등록한다.

```text
Tool Registry

├── search_order
├── get_order
├── create_dispatch
├── cancel_dispatch
└── calculate_fare
```

Agent는 Registry에 등록된 Tool만 사용할 수 있다.

---

# 12. Context

Application은 Agent에게 현재 Application Context를 제공할 수 있다.

예:

```json
{
  "screen": "order_detail",
  "orderId": "12345",
  "selectedItems": [
    "A",
    "B"
  ]
}
```

Context는 동적으로 변경될 수 있어야 한다.

```text
Screen A
 ↓
Context A

Screen B
 ↓
Context B
```

Context에는 AI가 현재 요청을 처리하는 데 필요한 최소한의 데이터만 포함하는 것을 권장한다.

---

# 13. Tool Calling

Agent는 Foundation Model의 결과를 기반으로 Tool Call을 생성한다.

```json
{
  "id": "call_123",
  "toolName": "create_dispatch",
  "arguments": {
    "pickup": "평택",
    "destination": "부산"
  }
}
```

Tool 실행 전에 반드시 다음 단계를 거친다.

```text
Tool Exists?
     ↓
Argument Validation
     ↓
Policy Evaluation
     ↓
Confirmation
     ↓
Execution
```

---

# 14. Tool Result

Tool 실행 결과는 플랫폼에 관계없이 공통 Semantic을 가져야 한다.

예:

```json
{
  "toolCallId": "call_123",
  "status": "success",
  "content": {
    "dispatchId": "D-38291"
  }
}
```

실패:

```json
{
  "toolCallId": "call_123",
  "status": "error",
  "error": {
    "code": "TOOL_EXECUTION_FAILED",
    "message": "배차 등록에 실패했습니다."
  }
}
```

---

# 15. Confirmation

중요한 Side Effect가 있는 Tool은 사용자 Confirmation을 요구할 수 있다.

예:

```text
User

"이 배차 취소해줘."

↓

Agent

↓

cancel_dispatch

↓

AgentTool Policy

confirmation = required

↓

Application Confirmation UI

"배차 #38291을 취소하시겠습니까?"

[취소] [확인]

↓

Tool Execution
```

Confirmation UI의 실제 표현은 Application이 담당할 수 있어야 한다.

AgentTool은 Confirmation 요청과 실행 lifecycle을 관리한다.

---

# 16. Risk Levels

초기 Specification에서는 다음 수준을 고려한다.

```text
LOW
MEDIUM
HIGH
```

예:

### LOW

```text
search
get
list
filter
```

### MEDIUM

```text
add_to_cart
favorite
update_preference
```

### HIGH

```text
create_order
payment
create_dispatch
cancel_dispatch
delete_account
```

Risk Level과 Confirmation의 정확한 관계는 Specification에서 정의한다.

---

# 17. Model Adapter

AgentTool은 Foundation Model 접근을 추상화한다.

```text
Agent Runtime

      ↓

ModelAdapter

      ↓

generate(...)
```

플랫폼별 Adapter:

```text
IOSFoundationModelAdapter

AndroidGeminiNanoAdapter

CloudModelAdapter

CustomModelAdapter
```

Application은 지원되는 경우 원하는 Model Adapter를 선택할 수 있어야 한다.

---

# 18. Model Availability

System On-device Model은 모든 Device에서 사용할 수 있는 것이 아니다.

따라서 AgentTool은 Runtime에서 모델 사용 가능 여부를 확인할 수 있어야 한다.

개념적 API:

```text
AgentTool.isAvailable()
```

또는:

```text
modelProvider.availability
```

결과 예:

```text
available

unsupportedDevice

unsupportedOS

modelNotReady

disabled

unknown
```

Application은 Availability에 따라 AI UI를 표시하거나 숨길 수 있어야 한다.

---

# 19. Platform Requirements

## 19.1 iOS

목표 구현:

```text
Swift
+
Apple Foundation Models
```

iOS SDK는 Apple Foundation Models의 Tool Calling 기능을 AgentTool Tool Specification에 연결한다.

Apple Foundation Model 관련 타입을 AgentTool Public API에 직접 노출하지 않는다.

---

## 19.2 Android

목표 구현:

```text
Kotlin
+
Gemini Nano
+
Android ADK / ML Kit GenAI
```

Android SDK는 Gemini Nano 기반 Tool Calling을 AgentTool Tool Specification에 연결한다.

Google ADK 또는 ML Kit 타입을 AgentTool Public API에 직접 노출하지 않는다.

---

## 19.3 Flutter

Flutter SDK는 Native SDK Wrapper로 구현한다.

```text
Flutter
 ↓
AgentTool Flutter
 ↓
Platform Bridge
 ↓
Android / iOS SDK
```

Dart에서 Tool Handler를 구현할 수 있어야 한다.

```text
Native Agent
 ↓
Tool Call
 ↓
Flutter Bridge
 ↓
Dart Handler
 ↓
Application UseCase
```

---

## 19.4 Web

Web SDK는 장기 지원 대상이다.

목표 기술:

```text
TypeScript
```

Web Application의 기존 Function 또는 Service를 Tool로 등록할 수 있어야 한다.

Browser Built-in AI 또는 Cloud Model을 Model Adapter로 연결할 수 있는 구조를 목표로 한다.

---

# 20. MCP Compatibility

AgentTool은 MCP Tool 개념과 가능한 한 호환성을 유지한다.

목표:

```text
Application Tool
        │
        ▼
AgentTool Registry
        │
   ┌────┴────┐
   ▼         ▼

Embedded   MCP
Agent      Server
```

하나의 Tool Definition을 Embedded Agent와 외부 MCP Agent 양쪽에서 재사용할 수 있는 방향을 고려한다.

단, MCP 호환성 때문에 AgentTool의 In-process Runtime 구조를 희생하지 않는다.

---

# 21. Developer Experience

AgentTool의 중요한 제품 목표 중 하나는 낮은 도입 비용이다.

이상적인 사용 경험:

```text
Existing Function

createDispatch(...)
```

↓

```text
@AgentTool(
    description = "배차를 생성합니다."
)
createDispatch(...)
```

또는:

```text
agent.registerTool(
    createDispatchTool
)
```

정도의 코드만으로 기존 기능을 AI에 노출할 수 있어야 한다.

SDK가 담당해야 하는 영역:

```text
Tool Registration

Schema

Model Tool Definition

Tool Selection

Argument Parsing

Validation

Policy

Confirmation

Execution

Result Mapping

Error Handling
```

---

# 22. Observability

Agent 실행 과정을 Application이 관찰할 수 있어야 한다.

예:

```text
onSessionStarted

onModelStarted

onToolSelected

onToolExecutionStarted

onToolExecutionCompleted

onConfirmationRequested

onCompleted

onError
```

이를 이용하여 Application은:

- Debug Logging
- Analytics
- Loading UI
- Agent Activity UI
- Performance Monitoring

등을 구현할 수 있다.

---

# 23. Privacy

On-device 모델 사용 시 Application Context와 사용자 입력은 기본적으로 Device 내부에서 처리되는 것을 목표로 한다.

Cloud Model Adapter를 사용하는 경우 Application 개발자가 데이터가 외부로 전송됨을 명확하게 인지할 수 있어야 한다.

AgentTool은 불필요한 Application Context를 자동으로 수집해서는 안 된다.

Application이 명시적으로 제공한 Context만 Agent에게 전달하는 것을 기본 원칙으로 한다.

---

# 24. Initial MVP

MVP의 핵심 목적은 다음 가설을 검증하는 것이다.

> On-device Foundation Model을 이용하여 사용자의 자연어 요청을 이해하고, Application이 등록한 Tool을 선택하여 실제 Domain Function을 안정적으로 실행할 수 있는가?

MVP에서는 완성된 범용 SDK보다 이 가설 검증을 우선한다.

---

# 25. MVP Scope

MVP에서 반드시 지원한다.

- Text Input
- On-device Foundation Model
- Tool Registration
- Tool Selection
- Tool Argument Generation
- Schema Validation
- Tool Execution
- Tool Result
- Application Context
- Multi-step Tool Calling
- Confirmation
- Basic Error Handling
- Basic Execution Logging

---

# 26. MVP Non-Goals

MVP에서는 다음을 구현하지 않는다.

- Voice Input
- 자체 Foundation Model
- RAG
- Vector Database
- Long-term Memory
- Multi-Agent System
- Browser UI Automation
- Mobile UI Automation
- Screenshot Understanding
- Agent Marketplace
- Tool Marketplace
- 자동 Tool 생성
- Cloud Management Console
- Enterprise Analytics
- 완전한 MCP Server
- 모든 Platform 동시 지원

---

# 27. MVP Platform

첫 번째 PoC 플랫폼은 iOS를 우선 고려한다.

```text
iOS
+
Apple Foundation Models
+
Tool Calling
+
Mock TMS Application
```

목표:

```text
User Natural Language

↓

Apple Foundation Model

↓

AgentTool

↓

Tool Call

↓

Swift Domain Function

↓

Result
```

이 흐름을 검증한다.

---

# 28. Second PoC

iOS PoC 성공 후 동일한 AgentTool Specification을 Android에 구현한다.

```text
Android
+
Gemini Nano
+
Tool Calling
```

검증 목표:

> 동일한 AgentTool Tool Specification을 서로 다른 Foundation Model에서 사용할 수 있는가?

이 단계에서 Specification의 플랫폼 독립성을 검증한다.

---

# 29. Initial Demo Domain

초기 Demo Application은 물류/TMS를 사용한다.

이 Domain을 선택하는 이유:

- Multi-step Task가 존재함
- Context가 중요함
- Tool Calling이 자연스럽게 적용됨
- Side Effect가 있는 작업이 존재함
- Confirmation 기능을 검증할 수 있음
- 실제 업무 Application과 유사한 복잡성을 가짐

---

# 30. TMS Demo Tools

초기 Tool 후보:

```text
get_current_order

search_location

resolve_location

get_vehicle_types

validate_dispatch

prepare_dispatch

create_dispatch

get_dispatch

cancel_dispatch
```

---

# 31. Primary Demo Scenario

사용자:

```text
"내일 오전 10시에 평택센터에서 부산센터까지
파렛트 8개를 5톤 윙바디로 배차해줘."
```

Agent 실행:

```text
User Input

↓

resolve_location
평택센터

↓

resolve_location
부산센터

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

↓

Result
```

결과:

```text
"배차가 등록되었습니다.

배차번호: D-38291"
```

실제 서버 API는 필요하지 않으며 Mock Repository를 사용할 수 있다.

---

# 32. Secondary Demo Scenario

Application Context:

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

Agent:

```text
Context Resolution

↓

get_dispatch

↓

prepare_cancel_dispatch

↓

Confirmation

↓

cancel_dispatch
```

이 Scenario를 통해 Context + Confirmation을 검증한다.

---

# 33. MVP Success Criteria

MVP는 다음 조건을 만족하면 성공으로 판단한다.

### Tool Selection

대표 테스트 요청에서 올바른 Tool을 선택할 수 있다.

### Argument Extraction

자연어에서 Tool 실행에 필요한 Parameter를 추출할 수 있다.

### Context Resolution

현재 Application Context를 Tool Argument 결정에 사용할 수 있다.

### Multi-step Execution

하나의 사용자 요청에서 2개 이상의 Tool을 연속적으로 실행할 수 있다.

### Confirmation

Confirmation이 필요한 Tool을 승인 없이 실행하지 않는다.

### Domain Function Execution

최종적으로 실제 Application Function이 실행된다.

### Model Independence Validation

iOS와 Android PoC에서 동일한 AgentTool Concept을 유지할 수 있다.

---

# 34. Long-Term Platform Roadmap

```text
Phase 1

Specification
+
iOS PoC


Phase 2

Android PoC


Phase 3

iOS SDK
+
Android SDK


Phase 4

Flutter Plugin


Phase 5

Web SDK


Phase 6

MCP Compatibility


Phase 7

Developer Automation
```

---

# 35. Future Developer Automation

향후 SDK 사용성을 개선하기 위해 Tool 등록 자동화를 고려한다.

예:

```text
Kotlin
→ Annotation + KSP

Swift
→ Macro

Dart
→ Annotation + Code Generation

TypeScript
→ Decorator / Typed Function
```

목표:

```text
기존 함수
+
최소 Metadata

↓

AgentTool Tool
```

장기적으로 Source Code 분석을 통한 Tool 후보 자동 생성도 검토할 수 있다.

---

# 36. Repository Strategy

프로젝트는 Monorepo로 관리한다. 다음은 목표 구조이며, 현재 존재하는 파일 목록이 아니다.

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
├── conformance/
│
├── examples/
│   ├── android/
│   ├── ios/
│   ├── flutter/
│   └── web/
│
├── scripts/
│
└── tooling/
```

---

# 37. Success Metrics

정식 SDK 단계에서는 다음 지표를 고려한다.

## Developer Experience

- SDK 설치 시간
- 첫 Tool 등록까지 걸리는 시간
- Tool 하나를 등록하는 데 필요한 코드량
- Platform 간 API 일관성
- Integration Error Rate

## Agent Quality

- Tool Selection Accuracy
- Argument Extraction Accuracy
- Multi-step Task Success Rate
- Invalid Tool Call Rate
- Confirmation Bypass Rate
- Tool Execution Failure Rate

## User Experience

- Task Completion Rate
- Task Completion Time
- Interaction Count
- Agent Feature Reuse Rate

---

# 38. Long-Term Vision

현재 Application은 사용자가 Application 사용법을 배워야 한다.

```text
User

↓

Learn UI

↓

Navigate UI

↓

Execute Function
```

AgentTool이 목표로 하는 Application은 사용자의 의도를 직접 이해할 수 있다.

```text
User Intent

↓

Embedded Agent

↓

AgentTool

↓

Application Capability

↓

Business Result
```

장기적으로 AgentTool의 목표는 모든 Application이 기존 GUI와 함께 **Natural Language Execution Interface**를 제공할 수 있도록 하는 것이다.

---

# 39. Product Definition

## One Line

> AgentTool turns application capabilities into tools that embedded AI agents can safely execute.

## Developer Perspective

> 기존 Application의 기능을 AI가 호출 가능한 Tool로 노출하고, On-device Agent가 해당 Tool을 안전하게 실행할 수 있도록 하는 SDK.

## End User Perspective

> 사용하던 앱이나 웹사이트를 떠나지 않고 자연어로 원하는 작업을 완료할 수 있게 해주는 기술.

---

# 40. Current Status

현재 AgentTool은 **기획 및 기술 검증 단계**다.

확정된 핵심 방향:

- Open Source SDK
- Existing Application 내부에 Agent 삽입
- UI Automation이 아닌 Tool Calling
- Application Domain Logic 재사용
- Platform-independent Specification
- Android / iOS Native SDK
- Flutter Native Wrapper
- 장기적인 Web 지원
- On-device First
- Model-independent Architecture
- Context-aware Tool Calling
- Multi-tool Execution
- Safety / Confirmation
- MCP Compatibility 고려
- Monorepo

아직 확정되지 않은 영역:

- 최종 Public API
- Tool Schema 세부 구조
- Context Schema
- Policy Schema
- Model Adapter Interface
- Android ADK 적용 방식
- Apple Foundation Models Adapter 세부 구조
- Flutter Bridge Protocol
- Web Model Strategy
- MCP Export 방식

이 항목들은 PoC 및 Specification 설계를 통해 순차적으로 결정한다.
