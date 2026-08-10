# AgentTool — Technology Stack

> Status: Draft  
> Version: 0.1.0  
> Product: AgentTool  
> Document Type: Technology Stack and Decision Record

---

## 1. Purpose

이 문서는 AgentTool의 플랫폼별 기술 스택과 공통 개발 기반을 정의한다.

AgentTool은 Android, iOS, Flutter, Web에서 일관된 Tool Semantic을 제공하되, 각 플랫폼의 네이티브 기능과 On-device AI 실행 환경을 최대한 활용한다. 특정 Foundation Model Provider나 아직 안정화되지 않은 플랫폼 API를 제품의 공통 계약으로 삼지 않으며, 모든 플랫폼 구현의 Source of Truth는 공통 Specification과 JSON Schema다.

본 문서에서 `확정`은 현재 프로젝트의 기본 선택을, `PoC 검증`은 실제 기기·SDK·배포 조건을 확인한 뒤 채택 여부를 결정할 항목을 의미한다.

---

## 2. Guiding Principles

1. **Specification-first**  
   플랫폼 구현보다 Markdown Specification과 JSON Schema를 먼저 정의한다.
2. **On-device first**  
   가능한 경우 추론과 Tool orchestration을 기기에서 수행한다. 서버 또는 외부 모델은 명시적인 fallback이나 애플리케이션 선택으로만 사용한다.
3. **Native-first, shared semantics**  
   Android와 iOS는 각 플랫폼의 네이티브 언어와 패키지 생태계를 사용하되 외부 동작은 동일하게 유지한다.
4. **Provider isolation**  
   특정 AI Provider의 타입, 오류, 세션 객체를 AgentTool public API에 노출하지 않는다.
5. **MCP-aware, not MCP-dependent**  
   MCP와 상호 변환하기 쉬운 Tool 구조를 유지하지만, AgentTool의 앱 내 실행 모델과 정책 요구사항을 포기하지 않는다.
6. **Testable contracts**  
   공통 fixture와 conformance test로 플랫폼 간 동작 차이를 조기에 탐지한다.
7. **Progressive commitment**  
   안정성이나 공식 지원 범위가 불명확한 API는 PoC에서 검증하기 전까지 확정 기술로 기록하지 않는다.

---

## 3. Technology Summary

| Area | Selection | Status | Primary reason |
|---|---|---:|---|
| Repository | Monorepo | 확정 | Specification, SDK, fixture, 예제를 한 변경 단위로 관리 |
| Android SDK | Kotlin + Gradle | 확정 | Android 네이티브 API와 coroutine 생태계에 자연스럽게 통합 |
| iOS SDK | Swift + Swift Package Manager | 확정 | Apple 플랫폼과 Foundation Models 연동에 가장 직접적인 경로 제공 |
| Flutter SDK | Dart API + Native SDK wrapper + Platform Bridge | 확정 | 네이티브 구현을 재사용하면서 Flutter에 일관된 API 제공 |
| Flutter bridge generation | Pigeon | PoC 검토 | 타입 안전성과 boilerplate 절감 효과를 실제 API 규모로 검증 필요 |
| Web SDK | TypeScript + pnpm | 장기 지원 | 웹 및 Node.js 생태계 지원을 위한 기반을 유지하되 초기 네이티브 범위와 분리 |
| Common contract | Markdown + JSON Schema | 확정 | 사람이 읽는 Semantic과 기계 검증 가능한 계약을 함께 제공 |
| iOS model integration | Apple Foundation Models adapter | 확정 방향 | On-device 우선 전략과 Apple 네이티브 모델 기능 활용 |
| Android model integration | Gemini Nano 및 공식 Android GenAI/agent API adapter | PoC 검증 | 공식 API의 실제 가용성·기능·호환 범위가 변할 수 있음 |
| Interoperability | MCP compatibility 고려 | 확정 방향 | 외부 Tool 생태계와의 변환 및 연동 비용 절감 |
| Cross-platform validation | Conformance tests | 확정 | 플랫폼별 구현이 동일한 Semantic을 준수하는지 검증 |
| CI | GitHub Actions | 확정 | 플랫폼별 빌드, 스키마, 테스트를 하나의 변경 흐름에서 자동화 |

---

## 4. Repository Strategy

### 4.1 Monorepo

모든 SDK, 공통 규격, fixture, 예제와 테스트를 하나의 저장소에서 관리한다.

권장 초기 구조:

```text
agenttool/
├── docs/
│   ├── SPECIFICATION.md
│   └── TECH_STACK.md
├── schemas/
│   ├── tool.schema.json
│   ├── tool-call.schema.json
│   ├── tool-result.schema.json
│   └── agent-error.schema.json
├── fixtures/
│   └── conformance/
├── android/
│   ├── sdk/
│   └── sample/
├── ios/
│   ├── Sources/
│   ├── Tests/
│   └── Examples/
├── flutter/
│   ├── packages/
│   └── example/
├── web/
│   ├── packages/
│   └── examples/
└── .github/
    └── workflows/
```

실제 폴더 이름은 각 빌드 도구의 관례에 맞춰 조정할 수 있다. 중요한 규칙은 공통 계약과 fixture를 플랫폼 구현에서 분리하고, 각 SDK가 같은 입력으로 검증될 수 있게 유지하는 것이다.

### 선택 이유

- Specification 변경과 SDK 반영을 하나의 Pull Request에서 검토할 수 있다.
- 공통 conformance fixture의 버전 불일치를 줄인다.
- 플랫폼별 샘플과 릴리스 상태를 한곳에서 추적할 수 있다.
- 공통 CI 정책과 문서 검증 규칙을 재사용할 수 있다.

### 대안 및 보류 항목

- **플랫폼별 별도 저장소:** 독립 릴리스에는 유리하지만 초기 단계에서는 계약 동기화 비용이 더 크므로 보류한다.
- **Bazel 등 통합 빌드 시스템:** 대규모 저장소에서 장점이 있으나 Kotlin, Swift, Dart, TypeScript의 네이티브 도구를 대체할 필요가 아직 없어 도입하지 않는다.
- 각 SDK는 Monorepo 안에서도 독립 버전과 릴리스 주기를 가질 수 있다. 단일 버전 정책은 실제 릴리스 운영 경험 후 결정한다.

---

## 5. Common Specification and Schemas

### 5.1 Markdown Specification

`docs/SPECIFICATION.md`는 Tool, ToolCall, ToolResult, Context, Policy, Confirmation, Session, Event, Error의 플랫폼 독립적 의미를 정의한다.

Markdown은 다음 내용을 담당한다.

- 실행 순서와 상태 전이
- Validation 및 Policy Evaluation 규칙
- Confirmation이 필요한 조건
- 오류 의미와 복구 가능성
- Provider adapter와 Core의 책임 경계
- MCP와의 호환 범위 및 차이

### 5.2 JSON Schema

JSON Schema는 공통 Entity의 직렬화 형태와 fixture를 검증한다. 지원할 JSON Schema draft와 코드 생성 도구는 각 플랫폼의 호환성을 확인한 뒤 고정한다.

### 선택 이유

- Markdown만으로는 자동 검증이 어렵고, 코드 생성만으로는 Semantic을 충분히 설명하기 어렵다.
- JSON Schema를 중립 계약으로 두면 Kotlin, Swift, Dart, TypeScript 중 하나가 다른 플랫폼의 기준이 되는 문제를 피할 수 있다.

### 대안 및 보류 항목

- **Protocol Buffers:** 강한 타입과 코드 생성은 장점이지만 Tool schema의 JSON 친화성과 MCP 호환성을 우선해 기본 계약으로 채택하지 않는다.
- **OpenAPI:** HTTP API 기술에는 적합하지만 앱 내부 Tool 실행 계약 전체를 표현하기에는 범위가 다르다.
- **단일 언어 모델에서 다중 언어 코드 생성:** 생성기 자체가 Source of Truth가 될 위험이 있어 초기에는 사용하지 않는다. 반복 비용이 커질 경우 별도 검토한다.

---

## 6. Core Architecture

각 플랫폼 SDK는 다음 논리 계층을 유지한다.

```text
Application
    │
    ▼
AgentTool Public API
    │
    ├── Tool Registry
    ├── Validation
    ├── Policy / Confirmation
    ├── Session / Event Runtime
    └── Provider-neutral Models
             │
             ▼
       Provider Adapter
             │
             ├── Apple Foundation Models
             ├── Android on-device GenAI
             └── Optional external provider
```

Core는 Tool 등록, 입력 검증, 정책 평가, Confirmation, 실행 결과 정규화와 이벤트 생명주기를 소유한다. Provider adapter는 모델별 request/response와 tool-calling 표현을 공통 모델로 변환한다.

### Provider 타입 격리 규칙

- Public API는 AgentTool이 정의한 타입만 반환한다.
- Provider SDK 타입은 adapter 모듈 내부에서만 사용한다.
- Provider 오류는 원인을 보존하면서 공통 `AgentError`로 변환한다.
- 특정 Provider의 세션, 메시지, tool-call 객체를 애플리케이션 코드에 요구하지 않는다.
- Provider 전용 기능이 필요하면 공통 API를 오염시키지 않는 capability 또는 adapter configuration으로 노출한다.

이 경계는 Provider 교체, 테스트 double 사용, 지원 OS 차이 처리에 필수적이다.

---

## 7. Android Native SDK

### 기본 선택

- Language: Kotlin
- Build: Gradle
- Async model: Kotlin Coroutines 및 Flow를 우선 검토
- Distribution: Maven artifact 형태를 기본 후보로 사용
- Model integration: Gemini Nano와 Google이 공식 지원하는 Android GenAI/agent API를 adapter로 연결

### 선택 이유

- Kotlin은 Android 공식 개발 환경과 가장 잘 맞고, suspend/Flow로 session event와 multi-step tool calling을 표현하기 좋다.
- Gradle은 Android library, sample app, test variant와 배포 구성을 통합할 수 있다.
- 네이티브 SDK로 제공하면 기기 capability, lifecycle, 권한과 시스템 API에 직접 접근할 수 있다.

### PoC에서 검증할 항목

Android의 GenAI 및 agent 관련 API는 제품, SDK 버전, 기기, 지역, OS 요구사항에 따라 제공 범위가 달라질 수 있다. 따라서 아래 사항은 확정 구현으로 간주하지 않는다.

- AgentTool의 tool-calling 요구사항을 충족하는 공식 API와 정확한 SDK 선택
- Gemini Nano 접근 방식 및 지원 기기 범위
- structured output 또는 function/tool calling 지원 수준
- multi-step 호출과 session 상태 유지 방식
- streaming, cancellation, timeout 동작
- 모델 다운로드, 초기화, 저장 공간과 오프라인 동작
- 최소 Android/API level 및 배포 제한
- 공식 agent API가 앱 내 임의 Tool 실행을 안정적으로 중개할 수 있는지 여부
- 미지원 기기에서의 fallback 정책

PoC 결과에 따라 하나 이상의 adapter를 제공할 수 있다. Adapter 이름과 모듈 구조는 검증한 공식 API를 기준으로 결정하며, 현재 문서에서는 특정 실험적 API를 표준으로 고정하지 않는다.

### 대안 및 보류 항목

- **Cloud Gemini adapter:** 기기 미지원 시 대안이 될 수 있으나 On-device first 원칙상 기본 경로로 확정하지 않는다.
- **직접 모델 런타임 탑재:** 지원 범위는 넓힐 수 있지만 앱 크기, 성능, 라이선스와 운영 부담이 커 초기 범위에서 보류한다.
- **Java public API 우선 설계:** Java interoperability는 고려하되 Kotlin-first API를 우선한다. 별도 Java facade 필요성은 사용자 수요로 판단한다.

---

## 8. iOS Native SDK

### 기본 선택

- Language: Swift
- Package manager: Swift Package Manager
- Async model: Swift Concurrency (`async`/`await`, 필요 시 `AsyncSequence`)
- Model integration: Apple Foundation Models adapter

### 선택 이유

- Swift는 Apple 플랫폼 API와 concurrency, 타입 시스템을 직접 활용할 수 있다.
- Swift Package Manager는 SDK 소스, 테스트, 리소스와 의존성을 표준 방식으로 배포할 수 있다.
- Apple Foundation Models adapter는 지원 환경에서 On-device 추론을 우선하는 제품 방향과 일치한다.

### 구현 원칙

- Apple 프레임워크 타입은 adapter 내부에 유지한다.
- OS 및 기기 capability를 runtime에서 확인하고 명시적인 unavailable 결과를 제공한다.
- Tool schema와 호출 결과는 공통 AgentTool 타입으로 변환한다.
- availability annotation과 fallback 동작을 public API 문서에 명확히 기록한다.

### 대안 및 보류 항목

- **CocoaPods:** 기존 프로젝트 호환 요구가 확인되면 추가할 수 있으나 초기 배포는 Swift Package Manager에 집중한다.
- **외부 Cloud Model adapter:** 선택적 확장으로 둘 수 있지만 Core SDK의 필수 의존성으로 포함하지 않는다.
- **Core ML 기반 자체 agent runtime:** 커스텀 모델 요구가 생길 때 검토하며 초기 Foundation Models adapter의 대체재로 확정하지 않는다.

---

## 9. Flutter SDK

### 기본 선택

- Public API: Dart
- Architecture: Android/iOS Native SDK wrapper
- Bridge: Flutter platform channel 기반의 Platform Bridge
- Typed bridge generation: 필요 시 Pigeon 검토

Flutter에서 AgentTool Core를 Dart로 다시 구현하지 않고 Android와 iOS 네이티브 SDK를 감싸는 방식을 기본으로 한다. Dart 계층은 플랫폼 독립적인 사용 경험과 직렬화, 이벤트 전달을 담당하고 실제 네이티브 실행은 각 SDK에 위임한다.

### 선택 이유

- 네이티브와 Flutter 구현 간 Semantic drift를 줄인다.
- Apple 및 Android의 On-device API와 lifecycle 처리를 재사용한다.
- 플랫폼별 capability와 오류를 동일한 Dart 모델로 정규화할 수 있다.

### Pigeon 검토 기준

- 메시지와 method 수가 수동 channel 관리의 안전 범위를 넘는가
- sealed result, nullable field, streaming event 표현이 충분한가
- 생성 코드가 SDK 릴리스 및 하위 호환성 관리에 주는 영향은 무엇인가
- iOS/Android 양쪽의 오류 전달과 cancellation을 일관되게 처리하는가

PoC 전에는 Pigeon 사용을 확정하지 않는다. API 표면이 작다면 수동 bridge가 더 단순할 수 있다.

### 대안 및 보류 항목

- **Pure Dart 구현:** Web과 일부 로직을 공유할 수 있지만 네이티브 SDK와 이중 구현이 발생하므로 기본 선택에서 제외한다.
- **FFI:** C ABI가 없는 Swift/Kotlin 중심 구조에는 부가 계층이 필요하므로 현재는 적합하지 않다.
- **Federated plugin:** 플랫폼 구현과 인터페이스 패키지의 독립 배포가 필요해지면 채택한다.

---

## 10. Web SDK

### 기본 선택

- Language: TypeScript
- Package manager and workspace: pnpm
- Module strategy: ESM 우선, 실제 지원 환경에 따라 호환 빌드 검토
- Status: 장기 지원 범위

Web은 AgentTool의 장기 지원 플랫폼이다. 공통 Specification과 JSON Schema를 따르되 브라우저와 Node.js의 실행 환경 차이, 네이티브 On-device 모델 가용성, 보안 경계를 별도로 다룬다.

### 선택 이유

- TypeScript는 JSON Schema 및 웹 Tool 생태계와의 통합에 적합하다.
- pnpm workspace는 여러 패키지와 예제를 효율적으로 관리하며 Monorepo 구조에 잘 맞는다.
- Web 지원을 명시적으로 유지하면 Specification이 모바일 네이티브 전제에 과도하게 결합되는 것을 막는다.

### 대안 및 보류 항목

- 초기 릴리스에서 Web SDK를 Android/iOS와 동일한 완성도로 제공할지는 로드맵에서 결정한다.
- 브라우저 내 모델 API, WebGPU 기반 로컬 모델, 서버 Provider 중 무엇을 기본 adapter로 삼을지는 확정하지 않는다.
- npm, JSR 등 실제 배포 채널과 지원 runtime matrix는 Web PoC 후 결정한다.

---

## 11. MCP Compatibility

AgentTool은 MCP와 가능한 한 호환 가능한 Tool 정의를 유지한다.

우선 고려할 매핑:

| AgentTool | MCP-aligned concept |
|---|---|
| Tool `name` | Tool name |
| Tool `description` | Tool description |
| `inputSchema` | Tool input schema |
| ToolCall | Tool invocation |
| ToolResult | Tool result/content |
| AgentError | Error result 또는 transport error로의 정규화 |

### 호환 원칙

- MCP와 직접 변환 가능한 필드는 불필요하게 다른 형태로 정의하지 않는다.
- AgentTool 고유의 Policy, Confirmation, Application Context는 extension 또는 별도 runtime 계층으로 유지한다.
- MCP transport를 AgentTool Core의 필수 조건으로 만들지 않는다.
- 호환성은 명칭 유사성이 아니라 round-trip fixture와 실제 adapter test로 검증한다.

### 보류 항목

- MCP client/server transport를 어느 SDK 릴리스에 포함할지
- MCP의 변경에 따른 지원 버전 정책
- App-local Tool과 remote MCP Tool의 신뢰 및 권한 경계
- Tool result content type의 완전한 round-trip 범위

---

## 12. Testing Strategy

### 12.1 Conformance Tests

공통 fixture는 다음 시나리오를 포함한다.

- 유효하거나 유효하지 않은 Tool 정의
- ToolCall input validation 성공 및 실패
- Policy allow, deny, confirmation-required 결과
- Confirmation 승인, 거절, 만료
- ToolResult 성공, 구조화 오류, 취소, timeout
- multi-step tool calling과 최대 step 제한
- provider error에서 `AgentError`로의 변환
- 지원하지 않는 기기 또는 모델 capability
- MCP 변환 round-trip

각 플랫폼의 test runner는 같은 fixture를 읽어 동일한 기대 결과를 검증한다. 플랫폼 고유 테스트는 lifecycle, concurrency, bridge와 실제 Provider adapter 동작을 추가로 다룬다.

### 12.2 Test Layers

1. **Schema validation:** JSON fixture가 공통 Schema에 맞는지 확인
2. **Core unit tests:** Registry, validation, policy, state transition 검증
3. **Adapter contract tests:** Provider 응답 정규화와 capability 처리 검증
4. **Bridge tests:** Flutter 메시지, event, cancellation, error mapping 검증
5. **Integration tests:** 지원 기기/시뮬레이터에서 실제 SDK 연동 검증
6. **Sample smoke tests:** 공개 예제가 빌드되고 기본 흐름을 수행하는지 확인

실제 On-device 모델이 필요한 테스트는 일반 PR CI와 분리할 수 있다. Emulator나 simulator가 실제 모델 capability를 제공하지 않는 경우 이를 통과로 간주하지 않고, 별도 device test 상태로 명시한다.

---

## 13. Continuous Integration

GitHub Actions를 공통 CI 기반으로 사용한다.

권장 workflow:

```text
pull request
├── docs-and-schema
│   ├── Markdown lint/link check
│   ├── JSON Schema validation
│   └── shared fixture validation
├── android
│   ├── build
│   ├── unit test
│   └── lint
├── ios
│   ├── Swift build
│   └── Swift test
├── flutter
│   ├── analyze
│   ├── test
│   └── example build
└── web
    ├── typecheck
    ├── test
    └── package build
```

### 운영 원칙

- 경로 기반 필터를 사용할 수 있지만 공통 Schema나 fixture 변경 시 모든 conformance suite를 실행한다.
- dependency cache는 사용하되 lockfile을 기준으로 재현 가능성을 유지한다.
- release workflow는 build/test workflow와 분리한다.
- 서명, 배포 credential과 실제 기기 farm 연동은 최소 권한의 GitHub Environment/Secret으로 관리한다.
- 아직 지원하지 않는 플랫폼 job을 성공한 것처럼 두지 않고 명확히 비활성 또는 experimental로 표시한다.

### 대안 및 보류 항목

- 실제 Android/iOS 기기 테스트 서비스는 PoC 및 예산 검토 후 선정한다.
- 릴리스 자동화 도구와 changelog/versioning 정책은 첫 배포 전에 결정한다.
- GitHub Actions 성능이나 macOS runner 비용이 문제가 될 경우 self-hosted runner를 검토한다.

---

## 14. On-device First and Fallback Policy

On-device first는 모든 환경에서 On-device 실행만 허용한다는 뜻이 아니다. 기본 선택과 사용자 기대를 기기 내 처리에 두고, 불가능한 경우를 명시적으로 다룬다는 뜻이다.

SDK는 최소한 다음 capability를 구분할 수 있어야 한다.

- 모델 또는 관련 framework 사용 가능 여부
- 현재 기기의 지원 여부
- 필요한 모델 또는 리소스의 준비 상태
- tool calling/structured output/streaming 지원 여부
- 오프라인 실행 가능 여부

Fallback은 애플리케이션이 구성한다. SDK가 사용자의 동의나 앱 정책 없이 입력을 외부 Provider로 자동 전송해서는 안 된다. 외부 전송이 가능한 adapter는 데이터 경계, 개인정보 처리와 네트워크 요구사항을 문서화해야 한다.

---

## 15. Initial PoC Plan

### PoC A — Common Contract

- 최소 Tool, ToolCall, ToolResult, AgentError Schema 정의
- Kotlin, Swift, Dart, TypeScript에서 동일 fixture parse 및 validation
- 공통 오류와 optional field 해석 차이 확인

### PoC B — iOS Adapter

- Apple Foundation Models와 공통 Tool schema 연결
- multi-step 호출, cancellation, availability 확인
- Provider 타입이 public API로 새지 않는지 검증

### PoC C — Android Adapter

- 사용 가능한 공식 Android GenAI/agent API 후보 식별
- Gemini Nano 지원 조건과 실제 기기 동작 확인
- structured tool calling, streaming, session, cancellation 검증
- 지원하지 않는 기기의 명시적 오류 및 fallback hook 검증

### PoC D — Flutter Bridge

- 네이티브 SDK의 tool registration과 event stream 노출
- 수동 platform channel과 Pigeon의 코드량, 타입 안전성, 오류 전달 비교
- hot restart, lifecycle, cancellation 동작 확인

### PoC E — MCP Mapping

- 대표 Tool 정의와 호출 결과의 양방향 변환
- AgentTool extension field 보존 방식 검증
- 변환 불가능한 semantics를 명시적으로 목록화

PoC의 완료 조건은 데모 성공만이 아니라 지원 범위, 실패 조건, public API에 미치는 영향과 미해결 위험이 문서화되는 것이다.

---

## 16. Deferred Decisions

다음 항목은 현재 확정하지 않는다.

- Android의 정확한 GenAI/agent SDK 및 최소 지원 기기/OS
- Flutter bridge에 Pigeon을 사용할지 여부
- Web의 기본 model adapter와 첫 정식 지원 시점
- Cloud Provider adapter의 우선순위와 지원 목록
- 각 SDK의 독립 버전 또는 단일 버전 정책
- Schema 기반 코드 생성 도입 여부와 도구
- MCP transport의 포함 범위와 지원 버전
- 실제 기기 테스트 서비스와 release automation 도구

이 항목들은 PoC 결과와 초기 사용자 요구를 근거로 별도 Architecture Decision Record에서 확정한다.

---

## 17. Decision Summary

AgentTool은 Monorepo에서 Markdown Specification과 JSON Schema를 공통 계약으로 관리한다. Android는 Kotlin/Gradle, iOS는 Swift/Swift Package Manager로 네이티브 SDK를 제공한다. Flutter는 이 네이티브 SDK를 Dart와 Platform Bridge로 감싸며 Pigeon은 PoC 결과에 따라 결정한다. Web은 TypeScript/pnpm 기반 장기 지원 플랫폼으로 유지한다.

모델 연동은 adapter 경계 뒤에 격리한다. iOS는 Apple Foundation Models adapter를 기본 방향으로 삼고, Android는 Gemini Nano 및 공식 Android GenAI/agent API 후보를 실제 기기 PoC에서 검증한 뒤 정확한 구현을 결정한다. 모든 플랫폼은 공통 conformance fixture와 GitHub Actions CI로 Semantic 일관성을 검증하며, MCP 호환성을 고려하되 AgentTool의 Policy, Confirmation, Context 요구사항을 독립적으로 유지한다.

