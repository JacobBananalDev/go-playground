# Learning content standards

## Lessons

Each lesson should cover a focused concept and explain why it matters in real software. Use a clear directory name, a README with objectives, prerequisites, a runnable command, expected behavior, pitfalls, and optional follow-up exercises. Keep runnable programs independent and test reusable logic. Prefer deterministic output and examples without external services.

```text
fundamentals/hello-world/
├── README.md
└── main.go
```

Teach idiomatic Go rather than translating patterns mechanically from other languages. Explain tradeoffs when showing multiple approaches. Use synthetic data, not proprietary code or credentials.

## Challenges (planned GP-012 onward)

```text
challenges/beginner/sum/
├── challenge.json
├── README.md
├── starter/
│   ├── sum.go.tmpl
│   └── sum_test.go.tmpl
└── solution/
    ├── sum.go
    └── sum_test.go
```

Metadata will define stable IDs, titles, difficulty, topics, descriptions, hints, and asset paths. Final schema is deferred to GP-012. Starter code must compile after materialization, with at least one intentionally failing test; solutions must pass all tests. Keep unfinished starters out of root CI by using template extensions. Test materialized starters in isolated temporary directories. Make hints progressive and clearly label spoilers.

## Quality checklist

- [ ] Concept and learning objectives are clear.
- [ ] Example commands work from the documented directory.
- [ ] Go code is formatted, idiomatic, and appropriately commented.
- [ ] Tests cover typical inputs, edge cases, and relevant error paths.
- [ ] No nondeterministic sleeps, unnecessary dependencies, secrets, or machine-specific paths.
- [ ] Difficulty and prerequisites are accurate.
- [ ] Relevant roadmap acceptance criteria are satisfied.

Advanced lessons should explain cancellation, concurrency safety, and resource ownership when applicable. Use bounded workloads and temporary resources. Keep reference solutions separate from learner work.
