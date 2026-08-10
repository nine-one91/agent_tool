# AI Agent Contribution Workflow

## Purpose and Authority

**Purpose:** This document defines the execution workflow for AI coding agents
making changes to AgentTool.

**Authority:** It elaborates the immutable rules in `AGENTS.md`; it does not
redefine them. When guidance conflicts, use the following precedence:

```text
SPECIFICATION > platform implementation
PROJECT_STRUCTURE > ad-hoc repository layout
PRD > inferred product scope
```

## Before Starting

Use this checklist before changing the repository:

- [ ] Read `AGENTS.md` for immutable product, safety, and compatibility rules.
- [ ] Read the relevant `docs/` responsibility document, such as the PRD,
  architecture, repository structure, or contribution guide.
- [ ] For an execution-scope change, check the PRD and architecture for the
  UI Automation boundary; record any proposed exception as an architecture
  decision instead of inferring it from an implementation.
- [ ] Read the related `spec/` documents, schemas, and examples when they
  exist and affect the change.
- [ ] Inspect the target SDK or platform bridge when it exists.
- [ ] Inspect related tests, conformance cases, and fixtures when they exist.
- [ ] Run `git status` and identify existing user changes; preserve them unless
  the requested work explicitly includes them.

`spec/`, SDKs, bridges, tests, and fixtures described by repository documents
may be target structure rather than present implementation. Do not assume an
absent directory or module already exists; verify the current Git tree and
state planned work accurately.

## Specification Changes

Treat the platform-independent Specification as the source of truth. Do not
silently modify it to match one platform implementation; document the conflict
and why a specification change is required first.

Follow this order:

1. Update `spec` docs, schema, and example.
2. Add or update conformance cases.
3. Update native and web SDK implementations.
4. Update the Flutter wrapper.
5. Update examples.

For a new public concept, verify that Android, iOS, Web, the Flutter bridge,
and JSON Schema can represent its semantics. Prefer a platform extension for a
platform-only need rather than changing the shared contract.

## Platform SDK Changes

Keep Android, iOS, and Web as independent implementations of the
Specification. Reuse application domain logic through registered Tools rather
than automating UI. Preserve the runtime lifecycle: input/schema validation,
policy evaluation, Confirmation when required, execution, and normalized Tool
Result.

Do not introduce direct SDK-to-SDK dependencies or make a platform
implementation the source of truth. When changing a platform's public behavior,
check the affected conformance cases and the semantic compatibility of the
other platforms.

## Provider Adapter Changes

Keep Provider-specific SDK imports and types behind the adapter boundary. Core
and public types must stay Provider-neutral; inspect public APIs and imports for
Provider type leakage.

For each Provider change, verify:

- availability and On-device capability handling, including the behavior when a
  model is unavailable;
- mapping of native or Provider failures to common AgentTool error semantics;
- that the adapter preserves model output validation, policy, permission, and
  Confirmation gates before Tool execution;
- deterministic runtime coverage using a fake Provider, separate from tests
  requiring a real On-device model or external service.

## Flutter Wrapper Changes

Flutter is a wrapper over the Android and iOS native SDKs, not an independent
Agent Runtime, Provider client, or policy evaluator. Keep the shared contract
and lifecycle in the native SDKs.

When Dart Tool handlers are involved, verify the bidirectional bridge semantic:
native code can request Dart handler execution, Dart can return the normalized
Tool Result, and errors, permissions, and Confirmation outcomes retain the
common semantics. Flutter must use native public facades rather than directly
accessing Apple or Google Provider APIs.

## Documentation-Only Changes

Confirm that the document belongs to the right owner: product scope in the
PRD, architecture behavior in architecture documents, platform-independent
contract in the Specification, and repository placement/dependency rules in
`PROJECT_STRUCTURE.md`. Keep docs, examples, and current-status statements
accurate; do not describe planned SDKs or Provider support as available.

For a documentation-only change, validate links, terminology, stated status,
and consistency with the authoritative documents. Do not alter product scope or
contract semantics by inference.

## Validation

Apply the checks relevant to the change:

- Validate every model output against its input/schema before execution.
- Verify policy, permission, and Confirmation gates.
- Verify application business validation remains the executor's final
  responsibility.
- Verify common error semantic mapping.
- Check Provider type and import isolation.
- Check cross-platform representability of shared concepts.
- Run deterministic core/runtime tests without requiring a real On-device
  model; keep real-model tests separate.
- Report conformance status as **pass**, **fail**, or **planned**. Do not treat
  an unsupported feature as pass.
- Confirm docs, examples, and current-status statements are accurate.
- Review Git diff scope and preserve existing user changes.

## Completion Checklist

- [ ] The changed behavior follows the Specification and required schema/example
  updates are present.
- [ ] Model output input/schema validation, policy, permission, Confirmation,
  and application business validation were checked.
- [ ] Common errors and Provider isolation were checked where relevant.
- [ ] Cross-platform representation and Flutter bridge semantics were checked
  where relevant.
- [ ] Deterministic tests and applicable conformance checks were run; unavailable
  coverage is reported as fail or planned, never pass.
- [ ] Docs/examples/current status are accurate.
- [ ] `git diff` contains only intended scope and preserves user changes.
