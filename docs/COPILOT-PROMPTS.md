# GitHub Copilot — Task Prompts

Reusable, copy-and-paste prompts for Go Playground. Place this file at `docs/COPILOT-PROMPTS.md`. Keep `.github/copilot-instructions.md` as the repository-wide instructions; this guide is a manual prompt library, not an automatically loaded instruction file.

## How to use this guide

1. Find the task in `docs/ROADMAP.md` and switch to its designated branch yourself.
2. Paste its task-specific prompt into Copilot Chat (or select the relevant text and attach it). Ask for incremental guidance, then write the code yourself.
3. When finished, paste the verification prompt below with the task ID. Resolve findings yourself, then recheck.
4. Ask for commit and PR wording, review the diff, and commit/push yourself.

The roadmap is the source of truth for scope and acceptance criteria. If it changes, update this guide as needed. Prompts are not evidence that a task is complete. GP-000 is the already-established documentation bootstrap; the first implementation task is GP-001.

## Reusable prompts

### Verify a completed task (use now for GP-001)

```text
Read .github/copilot-instructions.md and relevant docs, including docs/ROADMAP.md. Review GP-001 on chore/initial-setup. I have implemented it myself and have not pushed yet. Inspect the working tree, staged and unstaged diff, and any local commits relative to main. Verify each acceptance criterion, the module path, minimum Go version, Hello World example, README and repository setup. Review docs/COPILOT-PROMPTS.md for consistency if present.

Run applicable non-source-modifying checks: go version, gofmt -l ., go vet ./..., go build ./..., go test ./..., and go run ./fundamentals/hello-world. Ask before commands that would download dependencies or modify tracked files. Report actual results, findings with file/line references, and each criterion as PASS, FAIL or NOT VERIFIED. Identify blockers and optional improvements separately. Do not edit files, mark tasks complete, commit, push or switch branches. Wait for me to make corrections.
```

### Start or resume a task

```text
Read .github/copilot-instructions.md and docs/ROADMAP.md. I am working on GP-XXX. Check the branch, existing implementation, prerequisites and task scope. Explain the next small step and why it matters. Give hints and relevant Go concepts, not a complete implementation. I will create files and write code. Do not edit or run Git write operations.
```

### Review my code or tests

```text
Review my current changes against the active task and repository conventions. Prioritize correctness, idiomatic Go, readability, error handling, portability and meaningful test coverage. Report issues by severity with file and line references, explain the reasoning, and give hints for fixes. Distinguish optional improvements. Do not modify or format files.
```

### Help me debug

```text
Inspect the error and relevant code. Explain the likely root cause, how to confirm it, and the smallest next debugging step. Give me hints before revealing a full solution. Do not edit files or install anything. If evidence is insufficient, tell me what to inspect next.
```

### Verify any task before committing

```text
Verify GP-XXX against docs/ROADMAP.md and the repository instructions. Inspect the diff and existing files. Run applicable non-source-modifying formatting, vet, build and test checks; ask first if downloads, tracked-file changes or elevated permissions are required. Include race tests when appropriate. Report actual commands and results, acceptance criteria PASS/FAIL/NOT VERIFIED, defects, limitations and untested platforms. Do not fix, format, commit, push or mark the task complete.
```

### Explicitly authorize a narrow change (optional)

```text
For this request only, implement [specific change] in [files or scope]. Follow the active task and repository instructions. Do not implement unrelated work. Explain changes and run applicable authorized checks. Report actual results and return to reviewer-first mode afterward. Do not commit or push.
```

### Prepare commit and pull request wording

```text
Review the actual diff for GP-XXX and suggest a Conventional Commit message, PR title and concise PR description with summary, changes, verification and limitations. Do not invent test results or claim acceptance criteria are met without evidence. Do not commit, push, open a PR or modify files.
```

### After merging

```text
Review the roadmap and current repository state. Tell me whether GP-XXX can be marked complete and identify the next eligible task, dependencies and branch name. Suggest Git commands for me to run. Do not change the roadmap or Git state yourself.
```

## Task-specific prompts

Each prompt is standalone. The default is guidance and verification, not code generation or autonomous implementation.

## Phase 1 — Repository foundation

### GP-001 — Initialize project foundation

- Branch: `chore/initial-setup`
- Suggested PR title: Initialize Go Playground project foundation

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-001 (chore/initial-setup). Inspect the current repository and check prerequisites before advising.

Focus: Clone the repository and create the task branch. Initialize go.mod with module github.com/JacobBananalDev/go-playground (adjust if repository owner differs). Select and document a supported minimum Go version. Add or review README, Go .gitignore, and MIT license. Create the first runnable Hello World example at fundamentals/hello-world/main.go. Review the existing planning documents under docs/; update them only if implementation decisions change. Acceptance: a fresh clone with a compatible Go toolchain can run go run ./fundamentals/hello-world and go test ./....

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-002 — Contributor documentation

- Branch: `docs/contributing-guide`
- Suggested PR title: Document development and contribution workflow

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-002 (docs/contributing-guide). Inspect the current repository and check prerequisites before advising.

Focus: Add CONTRIBUTING.md with setup, branching, PR, and lesson guidelines. Document supported operating systems and Go installation options. Add a PR template and issue templates for bugs and lesson requests. Acceptance: a new contributor can understand how to submit a lesson without maintainer assistance.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 2 — Developer onboarding and CI

### GP-003 — Environment setup scripts

- Branch: `chore/developer-setup`
- Suggested PR title: Add cross-platform development setup scripts

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-003 (chore/developer-setup). Inspect the current repository and check prerequisites before advising.

Focus: Add scripts/setup.sh and scripts/setup.ps1. Detect Go, report toolchain requirements, and run go mod download from the repository root. Give clear remediation instructions when Go is missing or incompatible; do not silently change system settings. Ensure repeated runs are safe and errors return nonzero exit codes. Acceptance: setup works with an existing compatible Go installation and gives actionable output when prerequisites are missing.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-004 — Optional global Go installers

- Branch: `chore/go-installers`
- Suggested PR title: Add opt-in Go installation for supported platforms

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-004 (chore/go-installers). Inspect the current repository and check prerequisites before advising.

Focus: Add scripts/install-go.sh and scripts/install-go.ps1. Support documented OS/architecture combinations and select an official Go release compatible with the project. Download official artifacts and verify published SHA-256 checksums before installation. Require explicit authorization for global installation, PATH changes, elevation, or replacement of an existing installation. Preserve existing installations by default; explain unsupported systems and manual installation alternatives. Test existing Go, missing Go, unsupported architecture, checksum failure, canceled installation, and repeated execution. Acceptance: no system modification happens without authorization; failures do not leave a silently broken installation. Document any untested platform rather than claiming support.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-005 — Continuous integration

- Branch: `ci/github-actions`
- Suggested PR title: Add cross-platform Go quality checks

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-005 (ci/github-actions). Inspect the current repository and check prerequisites before advising.

Focus: Create .github/workflows/ci.yml for pull requests and pushes to main. Pin supported Go toolchain versions in CI; test Linux, macOS, and Windows. Check formatting (gofmt -l must produce no files), go vet ./..., go build ./..., and go test ./.... Add race testing on a supported runner and dependency caching where useful. Grant minimal workflow permissions; avoid exposing secrets to untrusted fork PRs. Enable required passing checks on main once the workflow is stable. Acceptance: intentionally broken formatting or tests fail CI; the clean repository passes. Do not require another reviewer while operating as a solo maintainer unless one is available.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 3 — Learning content

### GP-006 — Add Go fundamentals lessons

- Branch: `feat/go-fundamentals`
- Suggested PR title: Add Go fundamentals lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-006 (feat/go-fundamentals). Inspect the current repository and check prerequisites before advising.

Focus: Variables, constants, types, control flow, functions. Each example runs independently.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-007 — Add collections and struct exercises

- Branch: `feat/collections-and-structs`
- Suggested PR title: Add collections and struct exercises

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-007 (feat/collections-and-structs). Inspect the current repository and check prerequisites before advising.

Focus: Arrays, slices, maps, structs, pointers, methods. Cover zero values and mutation.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-008 — Add interfaces and error handling lessons

- Branch: `feat/interfaces-and-errors`
- Suggested PR title: Add interfaces and error handling lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-008 (feat/interfaces-and-errors). Inspect the current repository and check prerequisites before advising.

Focus: Interfaces, composition, wrapped errors, errors.Is/As, defer. Test error paths.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-009 — Add generics and package organization lessons

- Branch: `feat/generics-and-packages`
- Suggested PR title: Add generics and package organization lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-009 (feat/generics-and-packages). Inspect the current repository and check prerequisites before advising.

Focus: Type parameters, constraints, modules, visibility, dependency management. Examples compile.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-010 — Add Go testing and benchmarking lessons

- Branch: `feat/go-testing`
- Suggested PR title: Add Go testing and benchmarking lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-010 (feat/go-testing). Inspect the current repository and check prerequisites before advising.

Focus: Table-driven tests, subtests, test helpers, benchmarks, fuzzing. Include deterministic tests.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-011 — Add file handling and JSON lessons

- Branch: `feat/files-and-json`
- Suggested PR title: Add file handling and JSON lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-011 (feat/files-and-json). Inspect the current repository and check prerequisites before advising.

Focus: Readers/writers, file operations, encoding/decoding, error handling. Use temporary directories in tests.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 4 — Test-driven challenges

### GP-012 — Define the challenge format

- Branch: `feat/challenge-format`
- Suggested PR title: Establish reusable test-driven challenge format

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-012 (feat/challenge-format). Inspect the current repository and check prerequisites before advising.

Focus: Define unique challenge IDs, title, difficulty, topic, description, hints, and paths in metadata (JSON initially). Store unfinished starter code and its tests as templates under challenges/, rather than active failing Go packages in the root module. Keep reference solutions in separate runnable/testable Go packages. Define a consistent test and solution layout. Acceptance: sample starter can be copied into a temporary workspace and tested; reference solution passes; root CI remains green.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-013 — Beginner challenges

- Branch: `feat/beginner-challenges`
- Suggested PR title: Add beginner test-driven Go challenges

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-013 (feat/beginner-challenges). Inspect the current repository and check prerequisites before advising.

Focus: Add challenges for functions, strings, slices, and maps. Provide hints, tests, and solutions; test normal and edge cases. Acceptance: each starter compiles but has at least one intended failing test, and each solution passes its full test suite.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-014 — Intermediate challenges

- Branch: `feat/intermediate-challenges`
- Suggested PR title: Add intermediate Go coding challenges

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-014 (feat/intermediate-challenges). Inspect the current repository and check prerequisites before advising.

Focus: Cover interfaces, error handling, generics, JSON, and file processing. Acceptance: each challenge uses the shared format and avoids external services unless explicitly documented.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 5 — CLI MVP

### GP-015 — CLI scaffolding

- Branch: `feat/cli-scaffolding`
- Suggested PR title: Introduce Go Playground CLI entry point

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-015 (feat/cli-scaffolding). Inspect the current repository and check prerequisites before advising.

Focus: Add cmd/playground/main.go and internal/cli/. Implement command routing, help, and version using the standard library. Provide consistent stdout/stderr behavior and exit codes. Test help, missing arguments, unknown commands, and version output. Acceptance: go run ./cmd/playground --help works; invalid commands fail clearly.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-016 — Challenge registry and discovery

- Branch: `feat/challenge-registry`
- Suggested PR title: Implement challenge metadata and discovery

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-016 (feat/challenge-registry). Inspect the current repository and check prerequisites before advising.

Focus: Add internal/challenges/ and a challenge registry. Validate metadata, reject duplicate IDs, and provide deterministic ordering. Implement playground list, list --level beginner, and show <id>. Acceptance: all published challenges can be discovered without hard-coding each one into CLI routing.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-017 — Embedded challenge distribution

- Branch: `feat/embedded-challenges`
- Suggested PR title: Embed learning resources in the CLI binary

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-017 (feat/embedded-challenges). Inspect the current repository and check prerequisites before advising.

Focus: Use go:embed in a package located at or above the assets it embeds (for example, a package in challenges/). Expose an asset filesystem to the registry and workspace manager. Decide how solutions are distributed and make their availability explicit. Acceptance: a built CLI can list and access its bundled exercises outside the source checkout, without network access.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-018 — Workspace initialization

- Branch: `feat/workspace-init`
- Suggested PR title: Add local learning workspace initialization

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-018 (feat/workspace-init). Inspect the current repository and check prerequisites before advising.

Focus: Implement playground init [path] and workspace metadata. Generate a compatible workspace go.mod where needed. Add playground start <id> to copy starter templates into the workspace. Prevent path traversal and accidental overwrite; handle existing workspaces safely. Acceptance: learners can start editing an exercise without cloning the source repository; existing work is preserved.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 6 — Execution and learning progress

### GP-019 — Add challenge execution and test commands

- Branch: `feat/challenge-runner`
- Suggested PR title: Add challenge execution and test commands

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-019 (feat/challenge-runner). Inspect the current repository and check prerequisites before advising.

Focus: Implement run <id> for runnable exercises and test <id> for all testable exercises. Invoke Go with argument arrays, no shell interpolation; use the workspace directory, cancellation, and exit-code propagation. Missing Go produces clear guidance.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-020 — Add hints and reference solutions

- Branch: `feat/challenge-hints`
- Suggested PR title: Add hints and reference solutions

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-020 (feat/challenge-hints). Inspect the current repository and check prerequisites before advising.

Focus: Implement hint <id> and solution <id>. Display without overwriting learner work; disclose spoilers.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-021 — Track local learning progress

- Branch: `feat/progress-tracking`
- Suggested PR title: Track local learning progress

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-021 (feat/progress-tracking). Inspect the current repository and check prerequisites before advising.

Focus: Store progress in local JSON, mark completion only on successful tests, provide progress and handle missing/corrupt state. Use safe writes and document concurrency limitations.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-022 — Add safe challenge reset

- Branch: `feat/challenge-reset`
- Suggested PR title: Add safe challenge reset

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-022 (feat/challenge-reset). Inspect the current repository and check prerequisites before advising.

Focus: Implement reset <id> with explicit confirmation before destructive changes. Reject paths outside the workspace and preserve unrelated files.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-023 — Harden workspace and command execution

- Branch: `security/workspace-path-validation`
- Suggested PR title: Harden workspace and command execution

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-023 (security/workspace-path-validation). Inspect the current repository and check prerequisites before advising.

Focus: Test traversal, symlinks, malicious metadata, and argument handling. Document that running Go code is not sandboxed and only trusted exercises should be executed.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-024 — Add end-to-end CLI coverage

- Branch: `test/cli-integration`
- Suggested PR title: Add end-to-end CLI coverage

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-024 (test/cli-integration). Inspect the current repository and check prerequisites before advising.

Focus: Exercise init, list, start, fail/pass tests, progress, and reset in temporary workspaces across supported platforms.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 7 — Advanced topics and projects

### GP-025 — Add goroutine and channel lessons

- Branch: `feat/concurrency-lessons`
- Suggested PR title: Add goroutine and channel lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-025 (feat/concurrency-lessons). Inspect the current repository and check prerequisites before advising.

Focus: Goroutines, channels, select, synchronization, cancellation; no goroutine leaks in tests.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-026 — Add advanced concurrency challenges

- Branch: `feat/worker-pool-challenges`
- Suggested PR title: Add advanced concurrency challenges

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-026 (feat/worker-pool-challenges). Inspect the current repository and check prerequisites before advising.

Focus: Worker pools, bounded queues, timeouts, backpressure. Validate cancellation and race-free behavior.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-027 — Add data structure implementations

- Branch: `feat/data-structures`
- Suggested PR title: Add data structure implementations

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-027 (feat/data-structures). Inspect the current repository and check prerequisites before advising.

Focus: Stack, queue, linked list, heap, tree; document complexity and test edge cases.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-028 — Add algorithm practice challenges

- Branch: `feat/algorithms`
- Suggested PR title: Add algorithm practice challenges

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-028 (feat/algorithms). Inspect the current repository and check prerequisites before advising.

Focus: Searching, sorting, recursion, graph traversal; document time and space complexity.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-029 — Add idiomatic Go design pattern examples

- Branch: `feat/design-patterns`
- Suggested PR title: Add idiomatic Go design pattern examples

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-029 (feat/design-patterns). Inspect the current repository and check prerequisites before advising.

Focus: Functional options, strategy, adapter, dependency injection; explain tradeoffs without forcing object-oriented patterns.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-030 — Add REST API mini-project

- Branch: `feat/http-api-project`
- Suggested PR title: Add REST API mini-project

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-030 (feat/http-api-project). Inspect the current repository and check prerequisites before advising.

Focus: HTTP routing, JSON, middleware, validation, graceful shutdown, httptest.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-031 — Add persistence mini-project

- Branch: `feat/sqlite-project`
- Suggested PR title: Add persistence mini-project

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-031 (feat/sqlite-project). Inspect the current repository and check prerequisites before advising.

Focus: CRUD, transactions, parameterized queries, migrations, temporary database tests. Keep additional dependencies isolated or documented.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-032 — Add background job processing mini-project

- Branch: `feat/background-service-project`
- Suggested PR title: Add background job processing mini-project

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-032 (feat/background-service-project). Inspect the current repository and check prerequisites before advising.

Focus: Context cancellation, retries, logging, scheduling, graceful shutdown. Keep core example portable; systemd integration optional.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-033 — Add profiling and performance lessons

- Branch: `feat/profiling-and-performance`
- Suggested PR title: Add profiling and performance lessons

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-033 (feat/profiling-and-performance). Inspect the current repository and check prerequisites before advising.

Focus: Benchmarks, allocation analysis, pprof, optimization tradeoffs. Include reproducible commands, not unsupported performance claims.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 8 — Distribution and community

### GP-034 — Publish cross-platform CLI releases

- Branch: `ci/release-pipeline`
- Suggested PR title: Publish cross-platform CLI releases

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-034 (ci/release-pipeline). Inspect the current repository and check prerequisites before advising.

Focus: Build binaries for supported OS/architecture pairs, generate checksums, publish versioned GitHub releases. Verify artifacts on supported runners.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-035 — Document CLI installation and usage

- Branch: `docs/cli-user-guide`
- Suggested PR title: Document CLI installation and usage

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-035 (docs/cli-user-guide). Inspect the current repository and check prerequisites before advising.

Focus: Document go install github.com/JacobBananalDev/go-playground/cmd/playground@latest, release binaries, PATH, workspace, troubleshooting, and uninstall. Verify instructions from a clean environment.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-036 — Prepare community contribution and launch materials

- Branch: `docs/community-launch`
- Suggested PR title: Prepare community contribution and launch materials

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-036 (docs/community-launch). Inspect the current repository and check prerequisites before advising.

Focus: Add curated learning index, screenshots or terminal examples, good-first-issue labels, code of conduct, and release notes. Share with relevant communities without spam.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-037 — Establish dependency and vulnerability maintenance

- Branch: `chore/security-policy`
- Suggested PR title: Establish dependency and vulnerability maintenance

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-037 (chore/security-policy). Inspect the current repository and check prerequisites before advising.

Focus: Add SECURITY.md, dependency update policy, and vulnerability scanning (e.g., govulncheck). Triage results and document exceptions.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Phase 9 — Optional product expansion

### GP-038 — Introduce interactive terminal learning interface

- Branch: `feat/terminal-ui`
- Suggested PR title: Introduce interactive terminal learning interface

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-038 (feat/terminal-ui). Inspect the current repository and check prerequisites before advising.

Focus: Browse, filter, and select challenges; preserve ordinary CLI usage and accessibility.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-039 — Add web-based learning catalog

- Branch: `feat/web-learning-catalog`
- Suggested PR title: Add web-based learning catalog

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-039 (feat/web-learning-catalog). Inspect the current repository and check prerequisites before advising.

Focus: Render lessons with Go templates, optionally HTMX; reuse existing metadata rather than duplicate content.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-040 — Add web learning progress

- Branch: `feat/web-progress`
- Suggested PR title: Add web learning progress

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-040 (feat/web-progress). Inspect the current repository and check prerequisites before advising.

Focus: Design persistence and privacy controls; introduce authentication only if required.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

### GP-041 — Prototype isolated online code execution

- Branch: `feat/isolated-code-execution`
- Suggested PR title: Prototype isolated online code execution

```text
Read .github/copilot-instructions.md, docs/ROADMAP.md and the relevant development, architecture, workflow or learning-content guides. We are working on GP-041 (feat/isolated-code-execution). Inspect the current repository and check prerequisites before advising.

Focus: Threat model untrusted code; isolate workloads, restrict network and filesystem access, enforce resource/time limits, and obtain security review before public execution. Never run arbitrary submitted code directly on the web server.

Guide me through this task in small steps. Explain the design choices, edge cases and how I can verify my work. I will create files, write the implementation and tests, and make decisions. Provide hints rather than complete solutions. Do not edit files, install tools, change Git state or implement future tasks unless I explicitly ask. When I request verification, report actual results against the roadmap acceptance criteria and distinguish untested behavior.
```

## Completion note

Use the generic verification prompt after each task. For optional web execution, require a documented threat model and security review before exposing untrusted code execution. Do not treat a local test or prototype as evidence of production readiness.
