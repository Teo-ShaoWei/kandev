---
created: 2026-12-18
status: completed
requirements:
  - REQ-AGENTS-RUNTIME-UPDATES-001
system_design:
  - ../../specs/agents/system-design/runtime-updates-01.md
legacy_specs: []
---

# Managed runtime pin refresh

## Overview

The scheduled managed runtime pin updater generated this delivery record after
the trusted catalogue and managed-runtime command validation passed. It records
one grouped review change and does not activate a runtime.

## Changed versions

| Package | Previous | Proposed |
| --- | --- | --- |
| `@agentclientprotocol/claude-agent-acp` | `0.100.0` | `0.118.1` |
| `@agentclientprotocol/codex-acp` | `2.5.0` | `2.16.1` |
| `@github/copilot` | `1.0.106` | `1.0.128` |
| `@google/gemini-cli` | `0.67.0` | `0.74.1` |
| `@openai/codex` | `0.166.0` | `0.179.0` |
| `@opencode/cli` | `2.2.5` | `2.6.4` |
| `opencode-ai` | `1.19.5` | `1.19.6` |
| `pi-acp` | `0.0.34` | `0.0.36` |

## Validation

- `node --test scripts/update-agent-runtime-pins.test.mjs` passed.
- `(cd apps/backend && go test -trimpath -tags fts5 ./internal/agent/agents ./internal/agent/managedruntime ./internal/agent/runtime/lifecycle ./internal/agent/hostutility ./internal/agent/settings/controller ./internal/agent/settings/handlers)` passed.

## Work orders

- [x] [Task 01: Refresh managed runtime pins](task-01-refresh-pins.md)
