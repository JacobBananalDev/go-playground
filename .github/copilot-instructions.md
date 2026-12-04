# GitHub Copilot repository instructions

## Project context

Go Playground is an open-source, hands-on Go learning repository. It will grow from independently runnable lessons into test-driven challenges and an optional installable CLI. The repository is initially documentation-only. Planned features are not implemented features.

- Module path: `github.com/JacobBananalDev/go-playground` (confirm repository owner before initializing).
- CLI entry point, when scheduled: `cmd/playground/main.go`.
- Target platforms: Linux, macOS, Windows.
- Prefer native Go commands and the standard library. Do not require Docker, Guix, YSH, or globally installed third-party tools.

## Read before implementing

- `docs/ROADMAP.md`: task IDs, branches, scope, dependencies, acceptance criteria.
- `docs/DEVELOPMENT.md`: toolchain, setup, validation.
- `docs/ARCHITECTURE.md`: component boundaries and deferred decisions.
- `docs/WORKFLOW.md`: Git and PR conventions.
- `docs/LEARNING-CONTENT.md`: lessons and challenges.

Identify the active GP task and inspect existing code before editing. If no task is specified, do not assume later phases are authorized. Implement only requested scope; avoid unrelated refactors, empty placeholder directories, speculative abstractions, and premature dependencies. Surface conflicts between instructions, the roadmap, and existing behavior.

## Go conventions

- Follow idiomatic Go and existing repository conventions; use `gofmt`.
- Use descriptive names, small cohesive functions, explicit error handling, and useful error context. Use `%w` when wrapping errors for inspection.
- Prefer concrete types until interfaces are needed. Keep `main` thin; place CLI logic under `internal/` when scheduled.
- Use context for cancellable operations; close resources and avoid goroutine leaks. Prefer deterministic concurrency tests over arbitrary sleeps.
- Read `go.mod` for the minimum toolchain. Do not bump Go versions or dependencies unless the task requires it. Explain any necessary new dependency.
- Use table-driven tests where useful, temporary directories for filesystem tests, and test normal, edge, and failure paths.
- Write comments to explain intent and tradeoffs, not obvious syntax. Document exported APIs appropriately.

## Learning content

Use focused runnable examples with explanatory READMEs and commands. Keep examples understandable and independent. Separate intentional starter failures from normal packages using templates; reference solutions must pass tests. Do not introduce the challenge schema before GP-012 or the CLI before GP-015 unless the maintainer changes the roadmap.

## Safety and portability

Never include proprietary code, secrets, real credentials, or user-specific machine paths. Avoid shell interpolation for subprocesses; use argument arrays, context cancellation, explicit working directories, and meaningful exit codes. Validate workspace paths and symlinks; preserve learner files. Never silently modify global settings, install Go, elevate privileges, or replace existing toolchains. Optional installers must use official artifacts, verify checksums, and require explicit consent. Do not represent Go execution as sandboxed.

Use portable Go filesystem APIs and account for platform differences in scripts and executable paths. Do not claim a platform was tested without evidence.

## Validation

After Go packages exist, run applicable checks:

```sh
go fmt ./...
go vet ./...
go build ./...
go test ./...
```

Run race tests on supported platforms when concurrency is involved. Use `go mod tidy` when module dependencies change and review resulting diffs. CI formatting checks should detect unformatted files rather than silently rewrite them. For documentation-only work, review links, examples, and roadmap consistency; do not create code just to run checks.

## Git and delivery

Use the roadmap branch names and Conventional Commits. GP-000 is the only planned direct-to-main exception. Do not create branches, commit, push, merge, open PRs, alter git config, or rewrite history unless explicitly asked. Do not add or remove attribution trailers without instruction. Never mark a task complete without satisfying its acceptance criteria and maintainer direction.

When reporting changes, include the task ID, concise summary, files changed, commands actually run and results, any blockers or untested platforms, and decisions that need maintainer review. Do not fabricate test results or claim future functionality exists.
