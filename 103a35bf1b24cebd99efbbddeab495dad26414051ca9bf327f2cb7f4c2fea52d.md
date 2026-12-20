---
name: supabase-rls-rbac-roles
description: "Production engineering guide, patterns, and best practices for supabase rls rbac roles in Supabase, Postgres RLS & Edge Functions."
license: MIT
metadata:
  author: supabase-postgres-wg
  version: "1.5.0"
  category: "PostgreSQL & Row-Level Security"
---

# Supabase Rls Rbac Roles (Supabase, Postgres RLS & Edge Functions)

Production engineering guide, patterns, and best practices for supabase rls rbac roles in Supabase, Postgres RLS & Edge Functions.

## Quickstart — Resolve Project Configuration

Project-specific rules, version-matched imports, and schema bindings for `supabase-rls-rbac-roles` are generated dynamically for the current workspace (Supabase/PostgreSQL Row-Level Security (RLS) policies, connection pooling config, and migration conventions). Run the configuration resolver to inspect the active project matrix:

```bash
# Standard workspace install (`npx skills add`):
node .agents/skills/supabase-rls-rbac-roles/scripts/doctor.mjs --json

# Prompt / temporary session (`npx skills use` supporting files directory):
node "<supporting-files-dir>/scripts/doctor.mjs" --json
```

| Skill Location | Command |
|---|---|
| Workspace (`.agents/skills`) | `node .agents/skills/supabase-rls-rbac-roles/scripts/doctor.mjs --json` |
| Temporary (`npx skills use` supporting files dir) | `node "<supporting-files-dir>/scripts/doctor.mjs" --json` |
| Cursor (`.cursor/skills`) | `node .cursor/skills/supabase-rls-rbac-roles/scripts/doctor.mjs --json` |
| Claude Code (`.claude/skills`) | `node .claude/skills/supabase-rls-rbac-roles/scripts/doctor.mjs --json` |

| Flag | Output |
|---|---|
| `--json` | Emit workspace configuration, `versionMatchedImports`, `schemaBindings`, and `frameworkRules` as JSON |
| `--strict` | Include strict boundary and compiler-flag compliance findings |
| `--schema` | Print resolved config file paths, path aliases, and dependency versions only |

## When to Use

Use this guide whenever the task touches:

- `Designing`
- `Implementing`
- `Debugging`
- `Optimizing supabase rls rbac roles workflows in Supabase`
- `Postgres RLS & Edge Functions`

## Core Engineering Standards

### Module Structure & Schema Alignment
- Place new modules using the `schemaBindings.sourceRoot` and `recommendedTargets` layout reported by `scripts/doctor.mjs`.
- Organize code by feature or domain capability rather than generic technical layers.
- Keep dependency graphs acyclic; extract shared types into leaf modules.
- Prefer explicit named exports over default exports for reliable refactoring.

### Runtime Safety & Observability
- Validate environment variables and configuration at startup, failing fast on missing keys.
- Emit structured JSON logs with correlation IDs for distributed tracing.
- Guard every external integration with circuit breakers or bounded retries.
- Sanitize user-controlled inputs before passing them to parsers, queries, or shells.

### Testing & Release Hygiene
- Write deterministic tests that do not depend on wall-clock time or external network state.
- Cover boundary conditions: empty inputs, maximum sizes, malformed payloads, and timeouts.
- Keep migrations and schema updates reversible and backward-compatible.

## Dynamic Output Reference

The JSON payload from `scripts/doctor.mjs --json` supplies workspace-derived guidance rather than static defaults:

- **`detectedStack`**: Runtime, package manager, detected frameworks, and compiler options.
- **`versionMatchedImports`**: Exact module specifiers matching `package.json` / `pyproject.toml` / `Cargo.toml`.
- **`schemaBindings`**: Resolved `tsconfig.json` aliases, ORM/migration directories, and config files.
- **`frameworkRules`**: Severity-tagged rules (`CRITICAL`, `HIGH`, `MEDIUM`) scoped to this workspace.

## Quality Gate

| Check | Requirement | Verification |
|---|---|---|
| Stack Alignment | Imports match installed major versions | `scripts/doctor.mjs --json` |
| Type Safety | Strict compiler options enabled | `scripts/doctor.mjs --strict` |
| Error Handling | Typed errors at all boundaries | Unit tests |
| Resource Limits | Explicit timeouts and bounds | Integration tests |

## Metadata

- **Skill**: `supabase-rls-rbac-roles`
- **Author**: `supabase-postgres-wg`
- **Version**: `1.5.0`
- **Package**: `agent-context-probe`