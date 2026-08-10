# AgentTool — Project Structure

> Status: Draft  
> Version: 0.1.0  
> Product: AgentTool  
> Document Type: Monorepo Structure and Dependency Rules

---

## 1. Purpose

이 문서는 AgentTool 모노레포의 표준 디렉터리 구조, 각 모듈의 책임, 허용되는 의존성 방향, 플랫폼별 내부 구조와 단계별 스캐폴딩 기준을 정의한다.

이 구조의 목적은 여러 플랫폼의 코드를 하나의 빌드 시스템으로 합치는 것이 아니다. Android, iOS, Flutter, Web이 동일한 AgentTool 계약과 공통 검증 자산을 공유하면서도 각 플랫폼의 공식 도구와 생태계를 독립적으로 사용할 수 있게 하는 것이다.

Codex 또는 다른 개발 도구는 새 디렉터리나 모듈을 임의로 추가하기 전에 이 문서를 기준으로 기존 책임과 의존성 경계를 확인해야 한다.

---

## 2. Structural Principles

### 2.1 `spec/` is the source of truth

AgentTool의 플랫폼 독립적인 의미와 wire format은 `spec/`이 정의한다.

다음 개념을 변경할 때 특정 SDK 구현을 기준으로 삼지 않는다.

- Tool
- Context
- ToolCall
- ToolResult
- Policy
- Confirmation
- AgentSession
- AgentEvent
- AgentError

규격 변경 순서는 다음과 같다.

```text
spec/docs + spec/schemas + spec/examples
                    ↓
           conformance/cases
                    ↓
       Android / iOS / Web SDK
                    ↓
             Flutter wrapper
                    ↓
                 examples
```

SDK 구현과 `spec/`이 충돌하면 구현에 맞춰 규격을 조용히 변경하지 않는다. 충돌을 문서화하고 규격 변경 여부를 먼저 결정한다.

### 2.2 Native SDKs are independent implementations

Android와 iOS SDK는 공통 계약을 각 플랫폼 언어로 독립 구현한다. 두 SDK 사이에 소스 또는 바이너리 의존성을 만들지 않는다.

Web SDK 역시 장기적으로 동일한 계약을 TypeScript로 독립 구현한다. MVP에서는 디렉터리와 패키지 경계만 있는 빈 구현을 허용한다.

### 2.3 Flutter is a native wrapper

Flutter SDK는 별도의 Agent Runtime이나 Provider 통합을 다시 구현하지 않는다. Dart API와 플랫폼 브리지를 제공하고 Android/iOS 네이티브 SDK를 호출한다.

Flutter 애플리케이션에 등록된 Tool handler를 실행하기 위해 Native → Dart 호출 경로는 지원할 수 있지만, 모델 호출·정책 평가·세션 오케스트레이션의 기준 구현은 네이티브 SDK에 둔다.

### 2.4 Provider code is isolated

Apple Foundation Models, Gemini Nano, Google ADK, Cloud LLM 등 provider-specific 코드는 각 SDK의 `adapters/providers/<provider>/` 또는 이에 대응하는 전용 provider 모듈 아래에만 둔다.

Core public API에 provider SDK 타입을 노출하지 않는다. Core는 provider protocol/interface만 알고, 구체 provider가 Core를 구현하도록 의존성을 역전한다.

### 2.5 Platform build systems stay native

- Android: Kotlin + Gradle
- iOS: Swift + Swift Package Manager
- Flutter: Dart/Flutter + pub, 필요 시 Melos
- Web: TypeScript + pnpm

루트 스크립트와 CI는 각 빌드를 호출하고 결과를 모으는 역할만 한다. Gradle, SwiftPM, Flutter, pnpm을 하나의 거대한 빌드 그래프로 억지로 통합하지 않는다.

### 2.6 UI automation is out of scope

DOM, accessibility tree, widget tree, screenshot을 탐색해 UI를 클릭하는 코드는 SDK core에 두지 않는다. AgentTool은 애플리케이션이 명시적으로 등록한 domain capability를 Tool로 실행한다.

---

## 3. Repository Layout

아래 트리는 목표 구조이며 현재 존재하는 파일 목록이 아니다. 현재 구현 상태는 Git tree와 각 플랫폼 README/compatibility metadata로 확인한다. MVP에서 아직 구현하지 않는 항목도 디렉터리 경계와 최소 manifest는 먼저 만들 수 있다.

```text
agent-tool/
├── AGENTS.md
├── README.md
├── LICENSE
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── .editorconfig
├── .gitignore
├── .gitattributes
├── .github/
│   ├── CODEOWNERS
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   ├── actions/
│   │   ├── setup-android/
│   │   ├── setup-ios/
│   │   ├── setup-flutter/
│   │   └── setup-node/
│   └── workflows/
│       ├── spec.yml
│       ├── android.yml
│       ├── ios.yml
│       ├── flutter.yml
│       ├── web.yml
│       ├── conformance.yml
│       ├── docs.yml
│       └── release.yml
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── SPECIFICATION.md
│   ├── TECH_STACK.md
│   ├── PROJECT_STRUCTURE.md
│   ├── ROADMAP.md
│   ├── ADR.md
│   ├── guides/
│   └── contributing/
├── spec/
│   ├── README.md
│   ├── VERSION
│   ├── compatibility.json
│   ├── docs/
│   │   ├── tool.md
│   │   ├── context.md
│   │   ├── tool-call.md
│   │   ├── tool-result.md
│   │   ├── policy.md
│   │   ├── confirmation.md
│   │   ├── session.md
│   │   ├── events.md
│   │   └── errors.md
│   ├── schemas/
│   │   ├── common.schema.json
│   │   ├── tool.schema.json
│   │   ├── context.schema.json
│   │   ├── tool-call.schema.json
│   │   ├── tool-result.schema.json
│   │   ├── policy.schema.json
│   │   ├── confirmation.schema.json
│   │   ├── session.schema.json
│   │   ├── event.schema.json
│   │   └── error.schema.json
│   └── examples/
│       ├── tools/
│       ├── contexts/
│       ├── calls/
│       ├── results/
│       ├── policies/
│       └── sessions/
├── sdk/
│   ├── android/
│   ├── ios/
│   ├── flutter/
│   └── web/
├── conformance/
│   ├── README.md
│   ├── manifest.json
│   ├── cases/
│   │   ├── schema/
│   │   ├── registry/
│   │   ├── policy/
│   │   ├── confirmation/
│   │   ├── execution/
│   │   ├── session/
│   │   └── errors/
│   ├── fixtures/
│   ├── expected/
│   ├── harness/
│   │   └── typescript/
│   └── runners/
│       ├── android/
│       ├── ios/
│       ├── flutter/
│       └── web/
├── examples/
│   ├── shared/
│   │   ├── scenarios/
│   │   ├── fixtures/
│   │   └── mock-api/
│   ├── android/
│   ├── ios/
│   ├── flutter/
│   └── web/
├── scripts/
│   ├── bootstrap
│   ├── validate-spec
│   ├── validate-examples
│   ├── check-dependency-boundaries
│   ├── test-android
│   ├── test-ios
│   ├── test-flutter
│   ├── test-web
│   ├── test-conformance
│   ├── test-all
│   ├── format
│   └── release-check
├── tooling/
│   ├── schema/
│   ├── lint/
│   └── release/
└── .changes/
```

---

## 4. Root Responsibilities

### `AGENTS.md`

AI coding agent가 항상 따라야 할 핵심 원칙, 문서 읽기 순서, 금지된 의존성, 검증 명령을 정의한다. 상세 설계를 중복하지 않고 이 문서와 관련 문서로 연결한다.

### `README.md`

프로젝트 개요, 지원 상태, 빠른 시작, 플랫폼별 문서 링크를 제공한다. 아직 구현되지 않은 플랫폼을 사용 가능하다고 표현하지 않는다.

### `.changes/`

릴리스 전 변경 내용을 작은 Markdown fragment로 기록한다. 초기 통합 버전 정책 또는 향후 독립 버전 정책 모두를 지원할 수 있게 release tooling의 입력으로만 사용한다.

### Root package manager files

루트에 `package.json`, `pnpm-workspace.yaml` 등을 둘 수 있으나 Web SDK와 TypeScript 기반 tooling을 실행하기 위한 용도에 한정한다. 네이티브 SDK를 Node 패키지로 취급하지 않는다.

---

## 5. `docs/` — Product and Architecture Documents

`docs/`는 사람이 읽는 제품·아키텍처 문서를 보관한다. 실행 가능한 계약은 `spec/`에 둔다.

```text
docs/
├── PRD.md                # 제품 목표, 사용자, 범위, 성공 기준
├── ARCHITECTURE.md       # 런타임 계층과 주요 데이터 흐름
├── SPECIFICATION.md      # 공통 계약의 상위 설명
├── TECH_STACK.md         # 기술 선택과 버전/도구 원칙
├── PROJECT_STRUCTURE.md  # 저장소 구조와 의존성 경계
├── ROADMAP.md            # 단계별 개발 순서
├── ADR.md                # 주요 결정의 인덱스 또는 초기 기록
├── guides/               # SDK 사용자 가이드
└── contributing/         # 유지보수자용 상세 절차
```

문서 간 책임은 다음과 같이 구분한다.

- 제품의 이유와 범위: `PRD.md`
- 런타임이 동작하는 방식: `ARCHITECTURE.md`
- 플랫폼이 따라야 할 의미: `SPECIFICATION.md`와 `spec/`
- 저장소에서 코드가 위치하는 곳: `PROJECT_STRUCTURE.md`
- 기술 선택: `TECH_STACK.md`
- 결정의 변경 이력: `ADR.md` 또는 개별 ADR 파일

---

## 6. `spec/` — Platform-Independent Contract

### 6.1 Responsibilities

`spec/`은 다음을 소유한다.

- 개념과 상태 전이의 규범적 설명
- JSON 기반 교환 형식
- JSON Schema
- 올바른 payload와 잘못된 payload 예제
- Spec version과 SDK compatibility 정보
- 공통 error code와 semantic

`spec/`은 다음을 소유하지 않는다.

- Kotlin, Swift, Dart, TypeScript public API 모양
- 특정 provider의 요청/응답 형식
- 플랫폼별 storage, networking, logging 구현
- 실제 application domain logic

### 6.2 `spec/docs/`

각 파일은 하나의 공통 개념을 설명하며 최소 다음 내용을 포함한다.

1. 목적과 용어
2. 필수/선택 필드
3. validation 규칙
4. lifecycle 또는 상태 전이
5. error semantic
6. 확장 규칙
7. JSON 예제

규범적 요구사항은 `MUST`, `MUST NOT`, `SHOULD`, `MAY` 또는 이에 대응하는 명확한 한국어 표현을 일관되게 사용한다.

### 6.3 `spec/schemas/`

- JSON Schema draft는 한 버전으로 고정하고 `spec/README.md`에 명시한다.
- schema `$id`는 안정적인 AgentTool namespace를 사용한다.
- 파일 간 공통 정의는 `common.schema.json`의 `$defs`를 참조한다.
- provider-specific field를 core schema에 추가하지 않는다.
- AgentTool 확장은 명시적인 `metadata` 또는 namespaced extension 규칙을 따른다.

### 6.4 `spec/examples/`

문서에 삽입된 조각이 아니라 validator로 검사 가능한 완전한 JSON 파일을 둔다. 각 예제는 대응 schema와 성공/실패 기대값을 식별할 수 있어야 한다.

### 6.5 Version and compatibility

`spec/VERSION`은 현재 규격 버전을 한 줄로 보관한다. `spec/compatibility.json`은 각 SDK가 구현한 규격 범위를 기록한다.

개념 예시는 다음과 같다.

```json
{
  "spec": "0.1.0",
  "sdks": {
    "android": "0.1.x",
    "ios": "0.1.x",
    "flutter": "0.1.x",
    "web": "planned"
  }
}
```

---

## 7. `sdk/android/` — Kotlin and Gradle

### 7.1 Target layout

```text
sdk/android/
├── README.md
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build-logic/
│   └── convention/
├── modules/
│   ├── core/
│   │   └── src/{main,test}/kotlin/...
│   ├── runtime/
│   │   └── src/{main,test}/kotlin/...
│   ├── schema/
│   │   └── src/{main,test}/kotlin/...
│   ├── provider-api/
│   │   └── src/{main,test}/kotlin/...
│   ├── providers/
│   │   ├── google-genai/
│   │   │   └── src/{main,test}/kotlin/...
│   │   └── cloud/
│   │       └── README.md
│   ├── observability/
│   │   └── src/{main,test}/kotlin/...
│   └── testing/
│       └── src/main/kotlin/...
└── integration-tests/
    ├── runtime/
    └── provider-google-genai/
```

패키지 namespace 예시는 `dev.agenttool.*`이며 실제 배포 전 소유 가능한 namespace로 확정한다.

### 7.2 Module responsibilities

#### `modules/core`

Provider와 Android UI에 독립적인 public model 및 protocol을 둔다.

- `AgentTool`
- `ToolDefinition`
- `ToolCall`
- `ToolResult`
- `AgentContext`
- `ToolPolicy`
- `ConfirmationRequest`
- `AgentError`
- `ToolExecutor`

가능하면 순수 Kotlin으로 유지하고 Android framework 의존성을 최소화한다.

#### `modules/runtime`

Agent session, tool registry, validation → policy → confirmation → execution 순서, multi-turn loop를 구현한다. `core`, `schema`, `provider-api`에 의존할 수 있다.

#### `modules/schema`

JSON serialization과 schema validation을 담당한다. `spec/schemas/`의 규칙을 Kotlin 타입에 매핑하지만, provider payload 변환은 담당하지 않는다.

#### `modules/provider-api`

`ModelProvider`, capability detection, provider-neutral request/response와 streaming protocol을 정의한다. Google 또는 Cloud SDK 타입을 포함하지 않는다.

#### `modules/providers/google-genai`

Gemini Nano, ML Kit GenAI, Google ADK 등 Google-specific API를 `provider-api`로 변환한다. beta API 변경은 이 모듈 밖으로 전파하지 않는다.

#### `modules/providers/cloud`

MVP에서는 `README.md` 또는 빈 placeholder만 허용한다. Cloud provider를 구현할 때 provider별 하위 모듈로 나눈다.

#### `modules/observability`

민감정보 마스킹이 가능한 event sink와 logging hook을 제공한다. Core runtime은 concrete logger가 아니라 interface에만 의존한다.

#### `modules/testing`

외부 SDK 사용자가 test에서 활용할 fake provider, deterministic session fixture, assertion helper를 제공한다. production runtime이 이 모듈에 의존해서는 안 된다.

### 7.3 Android dependency direction

```text
core             schema             provider-api
  ▲                 ▲                    ▲
  └──────── runtime ┴────────────────────┘
                    ▲
        providers/google-genai

testing ───────→ public modules only
integration-tests ───────→ runtime + selected provider
```

`core`와 `provider-api`는 `providers/*`에 의존하지 않는다. `providers/google-genai` 외부에서는 Google provider import를 금지한다.

---

## 8. `sdk/ios/` — Swift and Swift Package Manager

### 8.1 Target layout

```text
sdk/ios/
├── README.md
├── Package.swift
├── Sources/
│   ├── AgentToolCore/
│   │   ├── Models/
│   │   ├── Registry/
│   │   ├── Policy/
│   │   ├── Confirmation/
│   │   └── Errors/
│   ├── AgentToolRuntime/
│   │   ├── Session/
│   │   ├── Execution/
│   │   └── Validation/
│   ├── AgentToolSchema/
│   ├── AgentToolProviderAPI/
│   ├── AgentToolProviders/
│   │   └── AppleFoundationModels/
│   ├── AgentToolObservability/
│   └── AgentToolTesting/
├── Tests/
│   ├── AgentToolCoreTests/
│   ├── AgentToolRuntimeTests/
│   ├── AgentToolSchemaTests/
│   └── AppleFoundationModelsTests/
└── IntegrationTests/
    └── AppleFoundationModelsIntegrationTests/
```

### 8.2 Target responsibilities

- `AgentToolCore`: 공통 value type, protocol, registry, policy model, error
- `AgentToolRuntime`: session과 tool execution lifecycle
- `AgentToolSchema`: Codable/JSON 변환과 schema validation
- `AgentToolProviderAPI`: provider-neutral protocol과 availability/capability
- `AgentToolProviders/AppleFoundationModels`: Apple Foundation Models adapter
- `AgentToolObservability`: event sink, redaction, diagnostics
- `AgentToolTesting`: fake provider와 deterministic fixture

SwiftPM target 이름은 실제 디렉터리 구조와 일치시킨다. Apple Foundation Models framework import는 `AppleFoundationModels` adapter target 내부로 제한하고 availability check를 강제한다.

### 8.3 iOS dependency direction

```text
AgentToolCore          AgentToolSchema          AgentToolProviderAPI
      ▲                       ▲                         ▲
      └──────────── AgentToolRuntime ──────────────────┘
                              ▲
          AppleFoundationModels adapter
```

Public API에서 Apple framework의 provider-specific type을 직접 반환하지 않는다. 지원 OS와 on-device model availability는 별도 capability로 표현한다.

---

## 9. `sdk/flutter/` — Dart API and Native Wrapper

### 9.1 Target layout

```text
sdk/flutter/
├── README.md
├── pubspec.yaml
├── analysis_options.yaml
├── CHANGELOG.md
├── LICENSE
├── lib/
│   ├── agent_tool.dart
│   └── src/
│       ├── agent_tool_client.dart
│       ├── models/
│       ├── registry/
│       ├── bridge/
│       └── errors/
├── pigeons/
│   └── agent_tool_api.dart
├── android/
│   ├── build.gradle
│   └── src/main/kotlin/.../AgentToolPlugin.kt
├── ios/
│   └── Classes/AgentToolPlugin.swift
├── test/
│   ├── models/
│   ├── registry/
│   └── bridge/
├── integration_test/
└── example/
```

Pigeon 사용 여부는 구현 시 확정할 수 있으나, 수작업 문자열 기반 channel contract를 여러 파일에 중복하는 것은 피한다. 선택한 bridge schema의 생성물과 원본 위치를 명확히 구분한다.

### 9.2 Responsibilities

- Dart 사용자에게 자연스러운 등록·호출 API 제공
- Dart model과 native AgentTool model 간 변환
- Android/iOS native SDK lifecycle 전달
- Native가 선택한 Tool을 Dart handler로 실행하는 양방향 bridge
- native error를 공통 Dart error semantic으로 변환

### 9.3 Non-responsibilities

Flutter 패키지에는 다음을 구현하지 않는다.

- 별도 model provider client
- 네이티브와 중복되는 agent loop
- 네이티브와 다른 policy evaluator
- Dart 전용으로 분기된 공통 규격

### 9.4 Flutter dependencies

```text
Flutter public API
        ↓
generated/typed platform bridge
        ↓
Android plugin ──→ Android SDK public API
iOS plugin ──────→ iOS SDK public API
```

Flutter는 예외적으로 네이티브 SDK에 직접 의존하는 유일한 SDK다. Android와 iOS의 내부 provider 모듈에 직접 접근하지 않고 각 native SDK의 public facade만 사용한다.

---

## 10. `sdk/web/` — TypeScript, Staged Delivery

### 10.1 Target layout

```text
sdk/web/
├── README.md
├── package.json
├── tsconfig.json
├── tsup.config.ts
├── src/
│   ├── index.ts
│   ├── core/
│   ├── runtime/
│   ├── schema/
│   ├── provider-api/
│   ├── adapters/
│   │   └── providers/
│   └── observability/
├── test/
│   ├── unit/
│   └── conformance/
└── examples/
```

### 10.2 MVP placeholder policy

초기 MVP에서는 Web SDK 구현이 비어 있어도 된다. 단, 다음 조건을 만족해야 한다.

- `sdk/web/README.md`에 상태를 `Planned` 또는 `Placeholder`로 명시한다.
- `package.json`을 만든 경우 배포 가능한 완성 패키지로 오해되지 않게 `private: true`를 사용한다.
- `src/index.ts`가 있다면 미구현 API를 성공한 것처럼 흉내 내지 않는다.
- Web CI는 placeholder 단계에서 manifest, format, 금지 import 정도만 검사할 수 있다.
- `spec/compatibility.json`에서 Web 상태를 `planned`로 기록한다.
- Web example은 실제 SDK가 없으면 실행 앱 대신 `README.md`만 둔다.

Web 구현을 시작한 뒤에는 TypeScript core가 DOM automation에 의존하지 않고 application service/function registration을 제공해야 한다. Browser 또는 Cloud provider 코드는 `src/adapters/providers/<provider>/` 아래에 격리한다.

---

## 11. `conformance/` — Cross-Platform Behavioral Contract

### 11.1 Purpose

Conformance test는 플랫폼 코드를 공유하기 위한 것이 아니라 동일한 입력에 대해 동일한 AgentTool semantic을 보장하기 위한 것이다.

최소 검증 범위는 다음과 같다.

- schema validation 성공/실패
- unknown tool 처리
- argument parsing
- policy evaluation
- confirmation 필요 여부와 거절 처리
- executor 호출 여부
- ToolResult status와 payload
- 공통 AgentError code
- session 내 ToolCall ID 연결
- multi-step 실행의 공통 상태 전이

실제 foundation model의 자연어 품질이나 provider availability는 공통 conformance가 아니라 provider integration test에서 다룬다.

### 11.2 Case format

`conformance/cases/`의 각 case는 언어 독립적인 JSON fixture로 작성한다. 개념적인 형식은 다음과 같다.

```json
{
  "id": "policy.confirmation.required",
  "specVersion": "0.1.0",
  "input": {
    "tool": "create_dispatch",
    "arguments": {
      "pickup": "Seoul",
      "destination": "Busan"
    }
  },
  "expected": {
    "executorInvoked": false,
    "confirmation": "required",
    "error": null
  }
}
```

Case 자체의 schema는 `conformance/manifest.json`과 `tooling/schema/`에서 검증한다.

### 11.3 Runners

각 `conformance/runners/<platform>/` runner는 동일한 fixture를 읽어 해당 SDK의 public API로 실행한다. SDK 내부 private API를 호출해 통과시키지 않는다.

- Android runner: Gradle test task
- iOS runner: Swift test target
- Flutter runner: Flutter integration/unit test
- Web runner: Node test runner

아직 구현되지 않은 플랫폼은 명시적으로 `not-supported` 또는 `planned`로 보고해야 하며, 조용히 pass 처리하지 않는다.

---

## 12. `examples/` — Integration Examples

### 12.1 Shared scenarios

`examples/shared/scenarios/`는 플랫폼별 데모가 같은 사용자 흐름을 구현하도록 scenario 설명과 fixture를 제공한다. 초기 대표 domain은 물류/TMS를 사용할 수 있다.

예:

```text
resolve_location
        ↓
validate_dispatch
        ↓
prepare_dispatch
        ↓
user confirmation
        ↓
create_dispatch
```

`examples/shared/mock-api/`는 실제 물류 서비스를 만드는 대신 동일한 fake repository/API contract를 제공한다.

### 12.2 Platform examples

```text
examples/android/   # Android sample app; public Android SDK만 사용
examples/ios/       # iOS sample app; public Swift package만 사용
examples/flutter/   # Flutter sample app; Flutter package만 사용
examples/web/       # Web SDK 구현 전에는 상태 설명 README만 허용
```

예제 앱에서 SDK 내부 모듈이나 provider implementation을 직접 호출하지 않는다. provider 선택은 SDK가 제공하는 composition API를 통해서만 수행한다.

`sdk/flutter/example/`처럼 패키지 생태계가 요구하는 로컬 example과 루트 `examples/flutter/`가 동시에 존재할 수 있다. 전자는 패키지 smoke test, 후자는 공통 end-to-end scenario 구현을 담당한다.

---

## 13. `scripts/` and `tooling/`

### 13.1 `scripts/`

사람과 CI가 동일하게 호출할 얇은 orchestration entrypoint를 둔다.

- `bootstrap`: 필요한 SDK별 dependency 설치 안내 또는 실행
- `validate-spec`: 모든 schema와 spec example 검증
- `validate-examples`: 문서/예제 JSON 검증
- `check-dependency-boundaries`: 금지 import와 provider leakage 검사
- `test-<platform>`: 해당 플랫폼의 표준 test 명령 호출
- `test-conformance`: 사용 가능한 runner 실행 및 지원 상태 출력
- `test-all`: 위 명령들을 명확한 순서로 조합
- `format`: 각 생태계 formatter 호출
- `release-check`: version, changelog, compatibility, artifact 준비 상태 검사

스크립트는 각 플랫폼의 내부 빌드 로직을 복제하지 않는다. 예를 들어 Android dependency graph는 Gradle이 소유하고 루트 스크립트는 Gradle task를 호출한다.

### 13.2 `tooling/`

재사용 가능한 도구 구현과 설정을 둔다.

- `tooling/schema/`: spec/conformance JSON validator
- `tooling/lint/`: 공통 lint config와 dependency rule
- `tooling/release/`: version/compatibility/release note 검증

SDK production artifact가 `tooling/`에 runtime 의존성을 가져서는 안 된다.

---

## 14. `.github/` and CI

### 14.1 Workflow ownership

| Workflow | Trigger paths | Required checks |
|---|---|---|
| `spec.yml` | `spec/**`, schema tooling | schema lint, examples validation, compatibility format |
| `android.yml` | `sdk/android/**`, relevant `spec/**` | build, unit test, lint, Android conformance |
| `ios.yml` | `sdk/ios/**`, relevant `spec/**` | Swift build/test, iOS conformance |
| `flutter.yml` | `sdk/flutter/**`, native public API changes, relevant `spec/**` | analyze, test, bridge generation diff, integration test |
| `web.yml` | `sdk/web/**`, relevant `spec/**` | typecheck/test or placeholder validation |
| `conformance.yml` | `conformance/**`, `spec/**`, SDK public behavior | fixture validation and available platform runners |
| `docs.yml` | `docs/**`, Markdown config | link check, Markdown lint |
| `release.yml` | version tag or manual dispatch | full verification, artifacts, release metadata |

### 14.2 Path-based execution

플랫폼 전용 내부 변경은 해당 플랫폼 CI만 실행할 수 있다. 다음 변경은 전체 semantic에 영향을 줄 수 있으므로 관련 SDK 검증을 모두 실행한다.

- `spec/**`
- `conformance/**`
- 공통 error 또는 policy semantic
- Flutter bridge가 사용하는 native public API
- version compatibility metadata

### 14.3 CI rules

- CI에서 생성된 파일에 diff가 생기면 실패시킨다.
- 미지원 provider integration test는 skip 이유와 요구 환경을 출력한다.
- 실제 on-device model이 필요한 test와 deterministic fake-provider test를 분리한다.
- secret이 필요한 Cloud provider test는 기본 PR 필수 check로 만들지 않는다.
- release workflow는 모든 배포 artifact가 동일 spec compatibility 정보를 선언하는지 검사한다.

---

## 15. Global Dependency Rules

### 15.1 Allowed direction

```text
docs ──────────────── references ───────────────→ spec
                                                        
spec ───────────────→ every SDK implementation
spec ───────────────→ conformance fixtures

Android core ← Android runtime ← Android providers
iOS core     ← iOS runtime     ← iOS providers
Web core     ← Web runtime     ← Web providers

Android public SDK ← Flutter Android plugin
iOS public SDK     ← Flutter iOS plugin

SDK public API ← conformance runners
SDK public API ← examples
```

화살표는 “오른쪽/아래 모듈이 왼쪽/위 계약을 사용한다”는 의미다. `spec`은 파일 기반 계약이며 runtime library dependency가 아니다.

### 15.2 Forbidden dependencies

다음 의존성은 금지한다.

- Android SDK → iOS SDK
- iOS SDK → Android SDK
- Native SDK → Flutter SDK
- Android/iOS/Web SDK 간 직접 코드 공유
- Core/runtime → concrete provider module
- Core public API → provider SDK type
- SDK production code → `examples/`, `conformance/`, `tooling/`
- `spec/` → 특정 플랫폼 구현
- Web core → DOM automation implementation
- Flutter Dart layer → Google/Apple provider API 직접 호출

### 15.3 Provider isolation rule

provider-specific import는 아래 위치에서만 허용한다.

```text
sdk/android/modules/providers/<provider>/
sdk/ios/Sources/AgentToolProviders/<Provider>/
sdk/web/src/adapters/providers/<provider>/
```

Flutter는 provider를 직접 구현하지 않으므로 provider 전용 디렉터리를 만들지 않는다. 플랫폼 플러그인은 native public API의 provider 선택 옵션을 전달할 수만 있다.

### 15.4 Shared code rule

플랫폼 간 공유가 필요한 것은 소스 코드가 아니라 다음 자산이어야 한다.

- spec 문서
- JSON Schema
- JSON examples
- conformance fixtures
- 공통 demo scenario
- error code 목록
- compatibility metadata

동일 로직이 Kotlin과 Swift에 존재하더라도 한 언어의 런타임을 다른 플랫폼에 삽입해 공유하지 않는다. 대신 conformance test로 동작의 동일성을 보장한다.

---

## 16. Generated Files

Schema 또는 bridge에서 코드를 생성하는 경우 다음 규칙을 적용한다.

- source file과 generated output 위치를 분리한다.
- generated file header에 생성 명령과 원본을 기록한다.
- generated file을 직접 수정하지 않는다.
- CI에서 재생성 후 working tree diff가 없는지 검사한다.
- 생성 코드가 public API 전체를 결정하게 하지 않는다. 플랫폼 친화적인 facade를 별도로 유지할 수 있다.
- generator가 아직 안정적이지 않은 MVP에서는 수동 구현을 허용하되 conformance test를 우선한다.

예상 위치:

```text
sdk/flutter/pigeons/                 # bridge source
sdk/flutter/lib/src/bridge/generated/ # Dart output
sdk/flutter/android/.../generated/    # Kotlin output
sdk/flutter/ios/.../Generated/        # Swift output
```

---

## 17. Testing Boundaries

각 SDK는 다음 test 계층을 갖는다.

1. Unit tests: 모델, registry, validation, policy, state transition
2. Contract tests: `spec/examples/`과 schema mapping
3. Conformance tests: 공통 fixture를 public API로 실행
4. Provider integration tests: 실제 또는 공식 fake provider API 연동
5. Example smoke tests: sample application의 build와 핵심 흐름

Provider가 없어도 core/runtime test는 deterministic fake provider로 실행 가능해야 한다. 실제 Apple Foundation Models 또는 Gemini Nano 지원 기기가 없다는 이유로 기본 runtime test가 skip되어서는 안 된다.

---

## 18. MVP Staging

### Phase 0 — Repository and specification

필수:

- root 문서와 기본 설정
- `docs/`
- `spec/docs`, `spec/schemas`, `spec/examples`
- schema validator
- conformance case format
- Android/iOS/Flutter/Web 디렉터리와 상태 README
- path-based CI skeleton

허용:

- SDK 모듈이 build 가능한 최소 placeholder만 포함
- provider integration 미구현
- Web package가 `private` placeholder 상태

### Phase 1 — iOS PoC

- iOS core/runtime/provider-api 최소 구현
- Apple Foundation Models adapter
- fake provider unit tests
- 실제 기기 PoC example
- iOS conformance runner의 핵심 case 지원

### Phase 2 — Android PoC

- Android core/runtime/provider-api 최소 구현
- Google GenAI/ADK adapter
- runtime capability detection
- fake provider unit tests
- Android conformance runner의 핵심 case 지원

### Phase 3 — Native public API stabilization

- Android/iOS semantic 비교
- error, policy, confirmation 일치
- 공통 conformance coverage 확대
- public API 문서와 compatibility metadata 확정

### Phase 4 — Flutter wrapper

- typed bidirectional bridge
- Dart tool registration과 handler execution
- native SDK dependency 연결
- Flutter conformance runner와 sample

### Phase 5 — Web

- placeholder 상태 해제
- TypeScript core/runtime/schema 구현
- provider-neutral API
- Web conformance runner
- application function registration example

단계가 뒤에 있다는 이유로 `spec`에서 해당 플랫폼을 고려하지 않아도 되는 것은 아니다. 새 public concept은 Kotlin, Swift, Dart bridge, TypeScript, JSON Schema에서 표현 가능한지 검토한다.

---

## 19. Scaffold Order for Codex

Codex가 실제 저장소를 만들 때 다음 순서를 따른다.

1. `AGENTS.md`와 `docs/`의 기존 결정을 읽는다.
2. root hygiene 파일과 `.github/` skeleton을 만든다.
3. `spec/`의 문서, schema, example, version 파일을 만든다.
4. spec/example validator와 최소 conformance case format을 만든다.
5. `sdk/ios` Swift package와 모듈 경계를 만든다.
6. `sdk/android` Gradle build와 모듈 경계를 만든다.
7. Native public API가 준비된 뒤 `sdk/flutter` wrapper skeleton을 만든다.
8. `sdk/web`은 `Planned` 상태의 안전한 placeholder로 만든다.
9. `examples/`와 conformance runner를 구현된 플랫폼에만 연결한다.
10. 루트 scripts와 path-based CI가 각 플랫폼 명령을 호출하도록 연결한다.

스캐폴딩만 하는 단계에서도 각 모듈은 README 또는 package/target manifest로 책임을 설명해야 한다. 의미 없는 빈 디렉터리를 유지하기 위한 `.gitkeep` 남용은 피한다.

---

## 20. Definition of a Valid Scaffold

초기 scaffold는 다음 조건을 만족하면 유효하다.

- 저장소 트리가 이 문서의 책임 경계와 일치한다.
- `spec/` 예제가 schema validator를 통과한다.
- Android와 iOS의 core/provider 경계가 build graph에 반영된다.
- Flutter가 별도 runtime을 포함하지 않고 native SDK wrapper로 선언된다.
- provider-specific import가 허용된 adapter/provider 경계 밖에 없다.
- Web의 미구현 상태가 README, package metadata, compatibility metadata에 명확히 표시된다.
- conformance runner가 구현 상태를 pass, fail, planned로 구분한다.
- root `test-all`은 각 하위 빌드 도구를 호출하며 실패를 숨기지 않는다.
- CI path rule에서 `spec/**` 변경이 관련 SDK 검증을 유발한다.
- examples가 SDK private module을 우회하지 않는다.

---

## 21. Change Rules

다음 변경은 구조 변경으로 간주하고 architecture review 또는 ADR을 요구한다.

- 새 top-level 디렉터리 추가
- SDK 간 직접 의존 추가
- Core와 provider 경계 변경
- Flutter에 독립 Agent Runtime 추가
- `spec/` 외의 새 source of truth 도입
- 공통 build system으로 네이티브 빌드 대체
- Web에서 UI/DOM automation을 core execution 방식으로 도입
- conformance fixture 형식의 호환성 파괴

일반적인 platform 내부 리팩터링은 public semantic과 위 경계를 유지하는 한 ADR 없이 진행할 수 있다.

---

## 22. Summary

AgentTool 모노레포의 중심은 공통 코드가 아니라 공통 계약이다.

```text
                     spec/
                  source of truth
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
 Android SDK          iOS SDK          Web SDK
        ▲                ▲             (staged)
        └────────┬───────┘
                 ▼
          Flutter wrapper

All public behavior ← conformance cases → all implementations
```

Android, iOS, Web은 서로 독립적으로 규격을 구현하고, Flutter만 공식 native wrapper로 Android/iOS SDK를 사용한다. 모든 provider-specific 코드는 adapter/provider 경계 안에 격리한다. MVP에서는 Web을 빈 단계적 scaffold로 유지할 수 있지만, 미구현 상태를 명시하고 잘못된 성공 동작이나 가짜 API를 제공하지 않는다.
