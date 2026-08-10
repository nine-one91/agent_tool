# AgentTool

AgentTool exposes capabilities of an existing application as Tools for an
embedded agent. It is an SDK project in planning and technical-validation
stage; do not represent planned APIs, SDKs, or Provider support as available.

## Project Definition

AgentTool makes existing applications agent-native without moving users to a
separate AI application. The agent selects application capabilities through
Tools; it does not discover or operate the application's UI.

The project targets platform-independent Tool semantics and model-independent
runtime architecture. Android and iOS are native SDKs; Flutter is their native
wrapper, and Web support follows the same shared semantics.

Treat the current repository tree as authoritative for what exists today.
Documents may describe target structure or planned components, so verify their
presence before changing or claiming support for them.

## Non-Negotiable Principles

- **Tool-first, not UI Automation.** Execute registered application Tools, not
  screenshots, DOM, accessibility trees, widget trees, buttons, or flows.
- **Explicit tool registration.** An application deliberately exposes each
  capability and its contract; an agent must not infer an unregistered Tool.
- **Shared application Domain Logic.** UI actions and agent Tools reuse the
  same application use cases or services; do not duplicate business logic for
  the agent.
- **Specification-first.** The platform-independent Specification and schemas
  define shared semantics; no platform implementation becomes the contract.
- **Provider-independent public API.** Keep Foundation Model and Provider SDK
  types, errors, and imports behind adapters.
- **On-device first with application-controlled fallback.** Prefer an available
  system on-device model, then optional local or cloud routing chosen by the
  application; never make a fallback implicit in the public contract.
- **Untrusted model output.** Treat Tool names, arguments, and generated data
  as untrusted input until the required gates have accepted them.
- **Application-owned final Business Validation.** The Tool executor and its
  domain layer retain final responsibility for business rules and side effects.
- **Safety by default.** Side-effecting Tools must support Confirmation. When a
  Tool Policy declares Confirmation `required`, approval is enforced before
  execution.
- **Small SDK integration surface.** Expose existing capabilities with minimal
  application changes; do not require an AI-only domain layer.
- **Native Android/iOS SDKs and Flutter native wrapper.** Flutter bridges the
  native SDKs and may bridge Dart handlers; it is not a separate agent runtime.
- **MCP-aware but not MCP-dependent.** Reuse compatible Tool concepts when
  useful, while preserving AgentTool Policy, Context, and Confirmation needs.

## Source of Truth

Read the document that owns a decision instead of copying its detail here.

- [PRD](docs/PRD.md): product scope and user-facing product boundaries.
- [ARCHITECTURE](docs/ARCHITECTURE.md): runtime layers, ownership, and data flow.
- [SPECIFICATION](docs/SPECIFICATION.md): normative platform-independent semantics.
- [TECH_STACK](docs/TECH_STACK.md): technology decisions and deferred choices.
- [PROJECT_STRUCTURE](docs/PROJECT_STRUCTURE.md): repository and dependency boundaries.
- [AI_AGENT_WORKFLOW](docs/contributing/AI_AGENT_WORKFLOW.md): operational procedure.

When documents conflict, use normative Specification semantics, repository
boundaries, and product scope from their respective owners. Do not silently
adapt the Specification to a platform implementation: first state the conflict,
why the change is needed, and its cross-platform effect.

## Required Reading Order

Before changing code or documentation:

1. Read this file for immutable product, safety, and compatibility rules.
2. Read the relevant source-of-truth document for the requested change.
3. Read related `spec/` documents, schemas, and examples when they exist.
4. Inspect the affected SDK, native bridge, tests, conformance cases, and fixtures.
5. Check `git status`; identify and preserve existing user changes unless the
   request explicitly includes them.

For a new public concept or changed shared behavior, read the Specification and
the detailed workflow before selecting an implementation approach.

## Change Rules

Follow the [AI Agent Contribution Workflow](docs/contributing/AI_AGENT_WORKFLOW.md)
for change-type sequencing, validation, and completion evidence.

Do not alter product scope, normative semantics, repository boundaries, or
technology commitments by inference from one implementation or an example.
Record a proposed exception or cross-document conflict before implementing it.

Keep platform implementations independent. A platform-local implementation
change may differ internally only when shared public semantics remain intact.
Use a platform extension for a platform-only concern rather than changing the
shared contract without need.

Update documents, schemas, examples, tests, and conformance coverage whenever
their owning contract or observed behavior changes. Keep current-status claims
accurate and distinguish available, planned, failed, and unverified support.

## Cross-Platform Public Concept Check

Before adding or changing a public Tool, Context, ToolCall, ToolResult, Policy,
Confirmation, Session, Event, or Error concept, confirm that it:

- is representable by Android and iOS public APIs;
- is representable by the Flutter bridge, including bidirectional Dart handlers
  when applicable;
- is representable by Web without creating Web-only core semantics;
- has an unambiguous JSON serialization and schema representation;
- is Provider-neutral in public names, values, errors, and imports; and
- is compatible with MCP where useful without introducing an unnecessary MCP
  dependency or conflicting with AgentTool safety semantics.

If any shared representation is impossible, document the limitation and prefer
a platform extension or an explicit Specification change.

## Safety and Execution Gates

Use this required Tool execution order:

```text
registry lookup -> argument parse -> input schema validation -> policy and
permission evaluation -> required confirmation -> executor -> application
business validation -> optional output validation -> ToolResult
```

Only registered Tools may execute. A failed lookup, parse, schema validation,
policy, permission, or Confirmation gate must prevent calling the executor.

Validate model-produced arguments before execution. Normalize failures into
common AgentTool error semantics instead of leaking native or Provider errors.
The executor must enforce final application Business Validation even after
earlier gates pass; model approval is never authorization for a side effect.

Provide enough Context to resolve the request, but minimize data sent to a
model. Observability must support disabling or masking sensitive data.

## Forbidden Dependencies and Patterns

Do not introduce:

- direct dependencies between platform SDKs;
- concrete Provider dependencies in core or runtime modules;
- Provider types or errors leaking through a public API;
- an independent Flutter agent runtime, Provider client, or policy evaluator;
- Web-core DOM automation or UI-driven capability execution;
- production-code dependencies on examples, conformance, or tooling modules;
- execution of an unregistered Tool; or
- bypasses of input validation, policy, permission, required Confirmation, or
  executor-owned Business Validation.

Do not replace Tool selection with UI automation, copy domain behavior into an
agent-only service, or make a Provider implementation the public source of truth.

## Completion Requirements

Before handoff, run and report the checks relevant to the change:

- applicable unit, integration, and deterministic runtime tests;
- affected conformance cases, reported as pass, fail, or planned only;
- documentation links, examples, schemas, and current-status statements;
- Provider isolation and dependency-boundary checks where relevant;
- cross-platform representation and Flutter bridge semantics where relevant;
- Tool validation, policy, permission, Confirmation, and final Business
  Validation behavior where relevant; and
- `git diff` and `git status` review for intended scope and preserved user work.

Do not claim tests, conformance, model availability, or platform support without
fresh evidence. Report unavailable coverage as planned or failed, never passed.

## Detailed Workflow

Use [AI_AGENT_WORKFLOW.md](docs/contributing/AI_AGENT_WORKFLOW.md) for the
step-by-step process for Specification, platform SDK, Provider adapter, Flutter
wrapper, and documentation-only changes. It expands this index but cannot
override these non-negotiable principles.
