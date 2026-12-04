# Development guide

> Planning-stage guide. Commands involving Go packages apply only after GP-001; scripts and CLI commands are not implemented yet.

## Prerequisites

- Git, a supported Go toolchain, and an editor (VS Code with the Go extension is recommended).
- Linux, macOS, and Windows are target platforms; verify support through CI before claiming it.
- Install Go from https://go.dev/doc/install if needed. Do not require Docker, Guix, YSH, or a global third-party CLI.

## Initial setup (GP-001)

```sh
git switch main
git pull --ff-only
git switch -c chore/initial-setup
go version
go mod init github.com/JacobBananalDev/go-playground
```

Confirm the repository owner matches the module path. Select a supported minimum Go version intentionally rather than assuming the newest installed compiler is required. Record the decision in this guide and `go.mod` when implementing GP-001. The `go` directive sets a minimum toolchain requirement, not an exact compiler pin. `GOTOOLCHAIN=auto` can select or download a newer compatible toolchain; CI should use an explicitly selected version and verify the effective compiler. Do not change a contributor's global Go settings automatically.

Add `fundamentals/hello-world/main.go` as the first runnable example. Once packages exist:

```sh
go run ./fundamentals/hello-world
go fmt ./...
go vet ./...
go build ./...
go test ./...
```

Use `go test -race ./...` on supported systems with the necessary compiler. Run `go mod tidy` after changing module dependencies; review `go.mod` and `go.sum` changes. Commit `go.sum` when generated. Never commit downloaded toolchains or build outputs.

## Planned onboarding

GP-003 introduces setup scripts that check prerequisites and download dependencies. GP-004 introduces optional installers with explicit consent, official downloads and checksum verification. Existing installations must be preserved by default. GP-005 introduces CI. Until these tasks are implemented, use native Go commands.

## Local CLI development (future)

```sh
go run ./cmd/playground --help
go build -o build/playground ./cmd/playground
```

On Windows use `build/playground.exe` for the executable. The CLI is planned for GP-015 onward; these commands are examples of the intended workflow.

## Troubleshooting

- `go version` and `go env GOTOOLCHAIN` help identify the effective toolchain.
- `go env GOMOD` identifies the active module.
- Check `PATH` if Go or installed Go tools are not discovered.
- Report the OS, architecture, Go version, command, and sanitized error when filing a bug.

See [ROADMAP.md](ROADMAP.md) for task order and [WORKFLOW.md](WORKFLOW.md) for PR conventions.
