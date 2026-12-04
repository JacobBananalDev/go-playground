# Go Playground — Development Roadmap

> An open-source Go learning repository featuring practical examples, test-driven challenges, design patterns, and real-world software engineering projects.

## 1. Vision and scope

Start as a lightweight practice repository, evolve into a reusable learning resource, and eventually offer a standalone CLI. A web platform is optional and should follow demonstrated demand, not precede useful learning content.

### Engineering principles

- Use standard Go commands and the standard library wherever practical.
- Support Linux, macOS, and Windows; do not require Docker, Guix, or YSH.
- Respect existing Go installations. Global installation is optional and explicitly authorized.
- Use `go.mod` for minimum Go requirements and automatic toolchain selection where supported. Pin the CI compiler separately for reproducibility.
- Keep `main` buildable and passing CI; keep unfinished exercises isolated from normal CI.
- Make each lesson understandable, runnable, testable, and independently useful.
- Never include proprietary work code, credentials, or personal information in examples.

## 2. Git workflow

Use GitHub Flow: short-lived branches from `main`, focused pull requests, passing CI, and squash merges where appropriate. No permanent `develop` branch is necessary.

```mermaid
flowchart LR
    A[main] --> B[Create task branch]
    B --> C[Implement and test]
    C --> D[Open pull request]
    D --> E[CI and review]
    E --> F[Merge into main]
    F --> G[Delete task branch]
    G --> B
```

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feat/` | New functionality or learning content | `feat/go-fundamentals` |
| `chore/` | Setup, maintenance, dependencies | `chore/initial-setup` |
| `fix/` | Correct existing behavior | `fix/challenge-runner` |
| `docs/` | Documentation-only changes | `docs/contributing-guide` |
| `refactor/` | Internal improvements without behavior changes | `refactor/cli-routing` |
| `test/` | Test-only improvements | `test/runner-edge-cases` |
| `ci/` | CI and release automation | `ci/github-actions` |
| `perf/` | Measured performance improvements | `perf/challenge-discovery` |
| `security/` | Security-specific hardening | `security/workspace-path-validation` |

For each task:

```bash
git switch main
git pull --ff-only
git switch -c chore/initial-setup
# Implement the task, review the diff, and run applicable checks.
git add .
git commit -m "Initialize Go Playground project foundation"
git push -u origin HEAD
```

Create a GitHub pull request, merge after checks pass, then update local `main`. Substitute the relevant branch and commit message for subsequent tasks. If the repository is completely empty, create and push the initial `main` commit first so PRs have a base branch.

## 3. Roadmap overview

| Phase | Milestone | Depends on |
| --- | --- | --- |
| 1 | Repository foundation | Initial `main` |
| 2 | Developer onboarding and CI | 1 |
| 3 | Go learning content | 1–2 |
| 4 | Test-driven challenges | 3 (first lessons) |
| 5 | CLI MVP | 4 (challenge format) |
| 6 | CLI execution and progress | 5 |
| 7 | Advanced topics and real-world projects | 3–4; can overlap 5–6 |
| 8 | Distribution and community | 5–6 |
| 9 | Optional terminal UI and web platform | 8; demand validated |

All implementation tasks are proposed and unchecked. GP-000 is a documentation-only bootstrap, to be marked complete after committing and pushing the initial planning files.

## Bootstrap — GP-000

- Branch: `main` (one-time documentation-only exception)
- Commit: `docs: establish project roadmap and development guidelines`
- [ ] Add `docs/` planning documents and `.github/copilot-instructions.md`.
- [ ] Commit and push to `main` before creating `chore/initial-setup`.
- Acceptance: planning files are present; no application code or CI is introduced.

## Phase 1 — Repository foundation

### GP-001 — Initialize project foundation

- Branch: `chore/initial-setup`
- PR title: Initialize Go Playground project foundation
- [ ] Clone the repository and create the task branch.
- [ ] Initialize `go.mod` with module `github.com/JacobBananalDev/go-playground` (adjust if repository owner differs).
- [ ] Select and document a supported minimum Go version.
- [ ] Add or review README, Go `.gitignore`, and MIT license.
- [ ] Create the first runnable Hello World example at `fundamentals/hello-world/main.go`.
- [ ] Review the existing planning documents under `docs/`; update them only if implementation decisions change.
- Acceptance: a fresh clone with a compatible Go toolchain can run `go run ./fundamentals/hello-world` and `go test ./...`.

### GP-002 — Contributor documentation

- Branch: `docs/contributing-guide`
- PR title: Document development and contribution workflow
- [ ] Add `CONTRIBUTING.md` with setup, branching, PR, and lesson guidelines.
- [ ] Document supported operating systems and Go installation options.
- [ ] Add a PR template and issue templates for bugs and lesson requests.
- Acceptance: a new contributor can understand how to submit a lesson without maintainer assistance.

## Phase 2 — Developer onboarding and CI

### GP-003 — Environment setup scripts

- Branch: `chore/developer-setup`
- PR title: Add cross-platform development setup scripts
- [ ] Add `scripts/setup.sh` and `scripts/setup.ps1`.
- [ ] Detect Go, report toolchain requirements, and run `go mod download` from the repository root.
- [ ] Give clear remediation instructions when Go is missing or incompatible; do not silently change system settings.
- [ ] Ensure repeated runs are safe and errors return nonzero exit codes.
- Acceptance: setup works with an existing compatible Go installation and gives actionable output when prerequisites are missing.

### GP-004 — Optional global Go installers

- Branch: `chore/go-installers`
- PR title: Add opt-in Go installation for supported platforms
- [ ] Add `scripts/install-go.sh` and `scripts/install-go.ps1`.
- [ ] Support documented OS/architecture combinations and select an official Go release compatible with the project.
- [ ] Download official artifacts and verify published SHA-256 checksums before installation.
- [ ] Require explicit authorization for global installation, PATH changes, elevation, or replacement of an existing installation.
- [ ] Preserve existing installations by default; explain unsupported systems and manual installation alternatives.
- [ ] Test existing Go, missing Go, unsupported architecture, checksum failure, canceled installation, and repeated execution.
- Acceptance: no system modification happens without authorization; failures do not leave a silently broken installation. Document any untested platform rather than claiming support.

### GP-005 — Continuous integration

- Branch: `ci/github-actions`
- PR title: Add cross-platform Go quality checks
- [ ] Create `.github/workflows/ci.yml` for pull requests and pushes to main.
- [ ] Pin supported Go toolchain versions in CI; test Linux, macOS, and Windows.
- [ ] Check formatting (`gofmt -l` must produce no files), `go vet ./...`, `go build ./...`, and `go test ./...`.
- [ ] Add race testing on a supported runner and dependency caching where useful.
- [ ] Grant minimal workflow permissions; avoid exposing secrets to untrusted fork PRs.
- [ ] Enable required passing checks on main once the workflow is stable.
- Acceptance: intentionally broken formatting or tests fail CI; the clean repository passes. Do not require another reviewer while operating as a solo maintainer unless one is available.

## Phase 3 — Learning content

Each lesson should contain a README with learning objectives, an explanation, runnable example, relevant edge cases, and tests for reusable logic.

| Task | Branch | Suggested PR title | Checklist / acceptance |
| --- | --- | --- | --- |
| GP-006 | `feat/go-fundamentals` | Add Go fundamentals lessons | [ ] Variables, constants, types, control flow, functions. Each example runs independently. |
| GP-007 | `feat/collections-and-structs` | Add collections and struct exercises | [ ] Arrays, slices, maps, structs, pointers, methods. Cover zero values and mutation. |
| GP-008 | `feat/interfaces-and-errors` | Add interfaces and error handling lessons | [ ] Interfaces, composition, wrapped errors, `errors.Is`/`As`, defer. Test error paths. |
| GP-009 | `feat/generics-and-packages` | Add generics and package organization lessons | [ ] Type parameters, constraints, modules, visibility, dependency management. Examples compile. |
| GP-010 | `feat/go-testing` | Add Go testing and benchmarking lessons | [ ] Table-driven tests, subtests, test helpers, benchmarks, fuzzing. Include deterministic tests. |
| GP-011 | `feat/files-and-json` | Add file handling and JSON lessons | [ ] Readers/writers, file operations, encoding/decoding, error handling. Use temporary directories in tests. |

## Phase 4 — Test-driven challenges

### GP-012 — Define the challenge format

- Branch: `feat/challenge-format`
- PR title: Establish reusable test-driven challenge format
- [ ] Define unique challenge IDs, title, difficulty, topic, description, hints, and paths in metadata (JSON initially).
- [ ] Store unfinished starter code and its tests as templates under `challenges/`, rather than active failing Go packages in the root module.
- [ ] Keep reference solutions in separate runnable/testable Go packages.
- [ ] Define a consistent test and solution layout.
- Acceptance: sample starter can be copied into a temporary workspace and tested; reference solution passes; root CI remains green.

Example layout:

```text
challenges/
└── beginner/
    └── sum/
        ├── challenge.json
        ├── README.md
        ├── starter/
        │   ├── sum.go.tmpl
        │   └── sum_test.go.tmpl
        └── solution/
            ├── sum.go
            └── sum_test.go
```

### GP-013 — Beginner challenges

- Branch: `feat/beginner-challenges`
- PR title: Add beginner test-driven Go challenges
- [ ] Add challenges for functions, strings, slices, and maps.
- [ ] Provide hints, tests, and solutions; test normal and edge cases.
- Acceptance: each starter compiles but has at least one intended failing test, and each solution passes its full test suite.

### GP-014 — Intermediate challenges

- Branch: `feat/intermediate-challenges`
- PR title: Add intermediate Go coding challenges
- [ ] Cover interfaces, error handling, generics, JSON, and file processing.
- Acceptance: each challenge uses the shared format and avoids external services unless explicitly documented.

## Phase 5 — CLI MVP

### GP-015 — CLI scaffolding

- Branch: `feat/cli-scaffolding`
- PR title: Introduce Go Playground CLI entry point
- [ ] Add `cmd/playground/main.go` and `internal/cli/`.
- [ ] Implement command routing, `help`, and `version` using the standard library.
- [ ] Provide consistent stdout/stderr behavior and exit codes.
- [ ] Test help, missing arguments, unknown commands, and version output.
- Acceptance: `go run ./cmd/playground --help` works; invalid commands fail clearly.

### GP-016 — Challenge registry and discovery

- Branch: `feat/challenge-registry`
- PR title: Implement challenge metadata and discovery
- [ ] Add `internal/challenges/` and a challenge registry.
- [ ] Validate metadata, reject duplicate IDs, and provide deterministic ordering.
- [ ] Implement `playground list`, `list --level beginner`, and `show <id>`.
- Acceptance: all published challenges can be discovered without hard-coding each one into CLI routing.

### GP-017 — Embedded challenge distribution

- Branch: `feat/embedded-challenges`
- PR title: Embed learning resources in the CLI binary
- [ ] Use `go:embed` in a package located at or above the assets it embeds (for example, a package in `challenges/`).
- [ ] Expose an asset filesystem to the registry and workspace manager.
- [ ] Decide how solutions are distributed and make their availability explicit.
- Acceptance: a built CLI can list and access its bundled exercises outside the source checkout, without network access.

### GP-018 — Workspace initialization

- Branch: `feat/workspace-init`
- PR title: Add local learning workspace initialization
- [ ] Implement `playground init [path]` and workspace metadata.
- [ ] Generate a compatible workspace `go.mod` where needed.
- [ ] Add `playground start <id>` to copy starter templates into the workspace.
- [ ] Prevent path traversal and accidental overwrite; handle existing workspaces safely.
- Acceptance: learners can start editing an exercise without cloning the source repository; existing work is preserved.

## Phase 6 — Execution and learning progress

| Task | Branch | Suggested PR title | Checklist / acceptance |
| --- | --- | --- | --- |
| GP-019 | `feat/challenge-runner` | Add challenge execution and test commands | [ ] Implement `run <id>` for runnable exercises and `test <id>` for all testable exercises. Invoke Go with argument arrays, no shell interpolation; use the workspace directory, cancellation, and exit-code propagation. Missing Go produces clear guidance. |
| GP-020 | `feat/challenge-hints` | Add hints and reference solutions | [ ] Implement `hint <id>` and `solution <id>`. Display without overwriting learner work; disclose spoilers. |
| GP-021 | `feat/progress-tracking` | Track local learning progress | [ ] Store progress in local JSON, mark completion only on successful tests, provide `progress` and handle missing/corrupt state. Use safe writes and document concurrency limitations. |
| GP-022 | `feat/challenge-reset` | Add safe challenge reset | [ ] Implement `reset <id>` with explicit confirmation before destructive changes. Reject paths outside the workspace and preserve unrelated files. |
| GP-023 | `security/workspace-path-validation` | Harden workspace and command execution | [ ] Test traversal, symlinks, malicious metadata, and argument handling. Document that running Go code is not sandboxed and only trusted exercises should be executed. |
| GP-024 | `test/cli-integration` | Add end-to-end CLI coverage | [ ] Exercise init, list, start, fail/pass tests, progress, and reset in temporary workspaces across supported platforms. |

Target user experience:

```bash
playground init ./my-go-learning
cd my-go-learning
playground list --level beginner
playground start sum
# Edit the exercise in your editor.
playground test sum
playground progress
```

`run` applies only to challenges with runnable programs; `test` is the primary workflow for library-style exercises.

## Phase 7 — Advanced topics and projects

These tasks can run in parallel with CLI development after the content conventions are established.

| Task | Branch | Suggested PR title | Checklist / acceptance |
| --- | --- | --- | --- |
| GP-025 | `feat/concurrency-lessons` | Add goroutine and channel lessons | [ ] Goroutines, channels, select, synchronization, cancellation; no goroutine leaks in tests. |
| GP-026 | `feat/worker-pool-challenges` | Add advanced concurrency challenges | [ ] Worker pools, bounded queues, timeouts, backpressure. Validate cancellation and race-free behavior. |
| GP-027 | `feat/data-structures` | Add data structure implementations | [ ] Stack, queue, linked list, heap, tree; document complexity and test edge cases. |
| GP-028 | `feat/algorithms` | Add algorithm practice challenges | [ ] Searching, sorting, recursion, graph traversal; document time and space complexity. |
| GP-029 | `feat/design-patterns` | Add idiomatic Go design pattern examples | [ ] Functional options, strategy, adapter, dependency injection; explain tradeoffs without forcing object-oriented patterns. |
| GP-030 | `feat/http-api-project` | Add REST API mini-project | [ ] HTTP routing, JSON, middleware, validation, graceful shutdown, `httptest`. |
| GP-031 | `feat/sqlite-project` | Add persistence mini-project | [ ] CRUD, transactions, parameterized queries, migrations, temporary database tests. Keep additional dependencies isolated or documented. |
| GP-032 | `feat/background-service-project` | Add background job processing mini-project | [ ] Context cancellation, retries, logging, scheduling, graceful shutdown. Keep core example portable; systemd integration optional. |
| GP-033 | `feat/profiling-and-performance` | Add profiling and performance lessons | [ ] Benchmarks, allocation analysis, pprof, optimization tradeoffs. Include reproducible commands, not unsupported performance claims. |

## Phase 8 — Distribution and community

| Task | Branch | Suggested PR title | Checklist / acceptance |
| --- | --- | --- | --- |
| GP-034 | `ci/release-pipeline` | Publish cross-platform CLI releases | [ ] Build binaries for supported OS/architecture pairs, generate checksums, publish versioned GitHub releases. Verify artifacts on supported runners. |
| GP-035 | `docs/cli-user-guide` | Document CLI installation and usage | [ ] Document `go install github.com/JacobBananalDev/go-playground/cmd/playground@latest`, release binaries, PATH, workspace, troubleshooting, and uninstall. Verify instructions from a clean environment. |
| GP-036 | `docs/community-launch` | Prepare community contribution and launch materials | [ ] Add curated learning index, screenshots or terminal examples, good-first-issue labels, code of conduct, and release notes. Share with relevant communities without spam. |
| GP-037 | `chore/security-policy` | Establish dependency and vulnerability maintenance | [ ] Add SECURITY.md, dependency update policy, and vulnerability scanning (e.g., govulncheck). Triage results and document exceptions. |

Release suggestion: `v0.1.0` after CLI discovery and workspace initialization; `v0.2.0` after execution and progress; `v1.0.0` only when the public CLI contract and core workflow are stable. These are proposed milestones, not scheduled release promises.

## Phase 9 — Optional product expansion

Do not start these until the core resource is useful and there is evidence of user interest.

| Task | Branch | Suggested PR title | Checklist / acceptance |
| --- | --- | --- | --- |
| GP-038 | `feat/terminal-ui` | Introduce interactive terminal learning interface | [ ] Browse, filter, and select challenges; preserve ordinary CLI usage and accessibility. |
| GP-039 | `feat/web-learning-catalog` | Add web-based learning catalog | [ ] Render lessons with Go templates, optionally HTMX; reuse existing metadata rather than duplicate content. |
| GP-040 | `feat/web-progress` | Add web learning progress | [ ] Design persistence and privacy controls; introduce authentication only if required. |
| GP-041 | `feat/isolated-code-execution` | Prototype isolated online code execution | [ ] Threat model untrusted code; isolate workloads, restrict network and filesystem access, enforce resource/time limits, and obtain security review before public execution. Never run arbitrary submitted code directly on the web server. |

## 4. Target repository architecture

This is the eventual structure, not a requirement to create empty directories in the first PR. Git does not track empty directories.

```text
go-playground/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── release.yml
│   └── pull_request_template.md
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
│   ├── beginner/
│   ├── intermediate/
│   ├── advanced/
│   └── assets.go
├── projects/
├── scripts/
│   ├── setup.sh
│   ├── setup.ps1
│   ├── install-go.sh
│   └── install-go.ps1
├── docs/                         # roadmap and development guides
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── README.md
├── go.mod
└── go.sum                 # when external dependencies require it
```

```mermaid
flowchart TD
    U[Developer] --> C[cmd/playground]
    C --> R[internal/cli]
    R --> G[Challenge registry]
    R --> W[Workspace manager]
    R --> E[Go process runner]
    R --> P[Progress store]
    G --> A[Embedded challenge assets]
    W --> L[Local learning workspace]
    E --> L
    E --> T[Installed Go toolchain]
    P --> S[Local progress JSON]
```

## 5. Definition of done

- [ ] Scope and acceptance criteria met; unrelated work split into another task.
- [ ] Code formatted; applicable build, vet, and tests pass.
- [ ] Error paths and platform-specific behavior tested or limitations documented.
- [ ] README/lesson/user documentation updated when behavior changes.
- [ ] No secrets, generated binaries, personal progress, or unintended files committed.
- [ ] CI passes and pull request describes what changed and how it was verified.
- [ ] Merge, delete task branch, and update roadmap or GitHub issue status.

Suggested local checks (once Go packages exist):

```bash
go fmt ./...
go vet ./...
go build ./...
go test ./...
# On platforms with race detector support:
go test -race ./...
```

## 6. GitHub project organization

Create one issue per GP task, with its checklist, branch, acceptance criteria, and dependencies. Use a GitHub Project board with **Backlog → Ready → In progress → In review → Done**. Suggested labels: `enhancement`, `documentation`, `challenge`, `cli`, `ci`, `security`, `good first issue`, `help wanted`, `bug`. Use phase milestones to organize related issues.

### Pull request template

```markdown
## Summary

## Related task
Closes #<issue-number>

## Changes
- 

## Verification
- [ ] Formatting
- [ ] Build
- [ ] Tests
- [ ] Documentation updated or not applicable

## Limitations / follow-ups
```

## 7. Start here

After GP-000 is committed, complete GP-001 first on `chore/initial-setup`. Keep optional installers, contributor docs, and CI as subsequent focused PRs rather than putting the entire foundation into one large change. Start publishing lessons after basic checks work; defer the CLI until a stable challenge format and several useful challenges exist.

The first meaningful milestone is a clean public Go learning repository that anyone with a supported Go installation can clone, run, and contribute to. Everything else should build on that foundation.
