# Go Playground

**A hands-on workspace for learning Go by building it, running it, and breaking it.**

Go Playground explores language fundamentals, concurrency, design patterns, and real-world software engineering practices through focused, independently runnable examples.

> Built for curious developers who learn better by writing code.

## Requirements

- Git
- Go 1.27.4 or later

The `go` directive in `go.mod` defines the minimum supported toolchain. This project uses native Go commands and does not require Docker or other global tooling.

## Quick start

Clone the repository and run the first lesson from the project root:

```sh
git clone https://github.com/JacobBananalDev/go-playground.git
cd go-playground
go run ./fundamentals/hello-world
```

You should see:

```text
Hello, World!
```

## Explore

```text
fundamentals/
└── hello-world/
    └── main.go
```

More learning areas will be added as the project grows:

- Language fundamentals
- Concurrency
- Data structures and algorithms
- Design patterns
- Test-driven challenges
- A future command-line learning workspace

## Development

Run the standard Go checks from the repository root:

```sh
gofmt -l .
go vet ./...
go build ./...
go test ./...
```

For setup details and contribution conventions, see [Development guide](docs/DEVELOPMENT.md) and [Workflow guide](docs/WORKFLOW.md).
