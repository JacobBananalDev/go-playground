# Architecture

This is a target architecture, not a description of implemented code. Start with one module and a Hello World example. Add directories only as their roadmap tasks need them.

## Goals

Provide independently runnable Go lessons, test-driven exercises, and eventually an installable offline-first CLI. Prefer the standard library, simple interfaces, and cross-platform behavior. A web platform is optional and outside the initial scope.

## Target layout

```text
go-playground/
├── .github/
│   ├── copilot-instructions.md
│   └── workflows/ci.yml
├── docs/
├── cmd/playground/main.go
├── internal/
│   ├── cli/
│   ├── challenges/
│   ├── workspace/
│   ├── runner/
│   └── progress/
├── fundamentals/
├── intermediate/
├── advanced/
├── data-structures/
├── algorithms/
├── design-patterns/
├── challenges/
├── projects/
├── scripts/
└── go.mod
```

## Boundaries

| Component | Responsibility |
| --- | --- |
| `cmd/playground` | Thin executable entry point, exit status |
| `internal/cli` | Parse arguments, dispatch commands, format output |
| `internal/challenges` | Validate metadata and discover challenges |
| `challenges` | Learning assets, embedded resources and reference solutions |
| `internal/workspace` | Initialize workspaces and safely copy/reset starter files |
| `internal/runner` | Invoke the Go toolchain with cancellation and exit status |
| `internal/progress` | Persist local completion state |

```mermaid
flowchart TD
    User[Developer] --> Main[cmd/playground]
    Main --> CLI[internal/cli]
    CLI --> Registry[Challenge registry]
    CLI --> Workspace[Workspace manager]
    CLI --> Runner[Go runner]
    CLI --> Progress[Progress store]
    Registry --> Assets[Embedded assets]
    Workspace --> Local[Local workspace]
    Runner --> Local
    Runner --> Go[Go toolchain]
    Progress --> JSON[Local JSON]
```

## Design constraints

- Keep executable entry points small and business logic testable. Introduce interfaces at actual boundaries, not speculatively.
- Use one root module initially. Lessons may use `package main` in independent directories; reusable functions should have tests.
- Keep intentionally unfinished challenge code as templates, not active failing packages. Reference solutions must pass the root test suite.
- Use `go:embed` from an asset-owning package at or above the files to embed. An installed CLI must not assume it runs inside its source checkout.
- Keep CLI output and errors separate. Use argument arrays with `os/exec`, explicit working directories, and context cancellation. Running Go code is not sandboxed; run only trusted content.
- Validate workspace paths and symlinks, protect learner files from overwrite, and require confirmation for destructive resets. Test on supported OSes.
- Store progress locally; avoid accounts, telemetry, databases, and network services until a task explicitly requires them. Document limitations of concurrent access to progress files.

## Decisions deferred

Exact minimum Go release, metadata schema details, CLI framework (standard library by default), local storage paths, release tooling, terminal UI, and web hosting will be decided in their respective tasks. Do not scaffold speculative abstractions in GP-001.
