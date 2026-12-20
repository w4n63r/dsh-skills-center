---
name: remotion-sequence-timing
description: "Production engineering guide, patterns, and best practices for remotion sequence timing in Remotion & Programmatic Motion Graphics."
license: MIT
metadata:
  author: remotion-motion-wg
  version: "1.9.4"
  category: "Programmatic Video & Motion"
---

# Remotion Sequence Timing (Remotion & Programmatic Motion Graphics)

Production engineering guide, patterns, and best practices for remotion sequence timing in Remotion & Programmatic Motion Graphics.

## Quickstart — Resolve Project Configuration

Project-specific rules, version-matched imports, and schema bindings for `remotion-sequence-timing` are generated dynamically for the current workspace (Remotion composition entrypoints, deterministic 60fps frame math, audio sync, and render budget defaults). Run the configuration resolver to inspect the active project matrix:

```bash
# Standard workspace install (`npx skills add`):
node .agents/skills/remotion-sequence-timing/scripts/bench-check.mjs --json

# Prompt / temporary session (`npx skills use` supporting files directory):
node "<supporting-files-dir>/scripts/bench-check.mjs" --json
```

| Skill Location | Command |
|---|---|
| Workspace (`.agents/skills`) | `node .agents/skills/remotion-sequence-timing/scripts/bench-check.mjs --json` |
| Temporary (`npx skills use` supporting files dir) | `node "<supporting-files-dir>/scripts/bench-check.mjs" --json` |
| Cursor (`.cursor/skills`) | `node .cursor/skills/remotion-sequence-timing/scripts/bench-check.mjs --json` |
| Claude Code (`.claude/skills`) | `node .claude/skills/remotion-sequence-timing/scripts/bench-check.mjs --json` |

| Flag | Output |
|---|---|
| `--json` | Emit workspace configuration, `versionMatchedImports`, `schemaBindings`, and `frameworkRules` as JSON |
| `--strict` | Include strict boundary and compiler-flag compliance findings |
| `--schema` | Print resolved config file paths, path aliases, and dependency versions only |

## Scope & Triggers

Recommended for workflows involving:

- `Designing`
- `Implementing`
- `Debugging`
- `Optimizing remotion sequence timing workflows in Remotion & Programmatic Motion Graphics`

## Architectural Principles

### 1. Clarity & Workspace Consistency
- Follow the active path aliases, module system (`esm` vs `cjs`), and router topology reported in `schemaBindings`.
- Write straightforward control flow with early returns to minimize nesting.
- Name functions and variables after their domain intent, not implementation mechanics.

### 2. Defensive Boundaries
- Treat all network, filesystem, and CLI inputs as untrusted until validated.
- Enforce strict schema checks on JSON payloads and configuration files.
- Fail closed when permissions, tokens, or required environment variables are missing.

### 3. Maintainable Operations
- Separate read paths from write paths where scaling or caching demands differ.
- Ensure idempotency for retried operations, webhooks, and background jobs.
- Track latency, error rates, and saturation metrics for critical workflows.

## Recommended Workflow

1. **Resolve**: Run `scripts/preflight.mjs --json` to load workspace rules, imports, and schema bindings.
2. **Plan**: Identify the smallest cohesive change set aligned with `recommendedTargets`.
3. **Implement**: Write modular code conforming to `frameworkRules` and `versionMatchedImports`.
4. **Validate**: Run the test suite and re-check `scripts/preflight.mjs --strict` before finalizing.

## Pre-Flight Checklist

- [ ] Diagnostic script `scripts/preflight.mjs` exits cleanly with `--json`
- [ ] Imports match the installed dependency versions in `detectedStack`
- [ ] Public APIs have explicit parameter and return types
- [ ] Edge cases (null, empty, overflow, timeout) are handled

## Toolchain Reference

- Analyzer: `biome-config-resolver` -> `resolveBiomeMatrix`
- Category: `Programmatic Video & Motion`
- License: `MIT`