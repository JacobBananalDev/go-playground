# Git and contribution workflow

## Bootstrap exception

GP-000 is a one-time documentation-only commit directly to `main`. Subsequent work uses GitHub Flow with short-lived branches and pull requests. No permanent `develop` branch.

## Task lifecycle

1. Select a GP task in [ROADMAP.md](ROADMAP.md), checking prerequisites.
2. Create or reference the corresponding GitHub issue if available.
3. Update local `main` and create the task's specified branch.
4. Implement only the task scope, review diffs, run applicable checks, and document limitations.
5. Commit using Conventional Commits, push the branch, and open a PR.
6. Merge after applicable checks pass; delete the merged branch and update task status.

```sh
git switch main
git pull --ff-only
git switch -c chore/initial-setup
# Implement GP-001 and review changes.
git status
git diff
git add <reviewed-files>
git commit -m "chore: initialize Go Playground project foundation"
git push -u origin HEAD
```

Replace `<reviewed-files>` with actual paths; do not paste it literally.

## Naming

| Branch prefix | Commit prefix | Purpose |
| --- | --- | --- |
| `feat/` | `feat:` | Features and new learning content |
| `fix/` | `fix:` | Bug fixes |
| `chore/` | `chore:` | Setup and maintenance |
| `docs/` | `docs:` | Documentation |
| `refactor/` | `refactor:` | Behavior-preserving changes |
| `test/` | `test:` | Testing |
| `ci/` | `ci:` | CI automation |
| `perf/` | `perf:` | Performance |
| `security/` | `fix:` or `chore:` | Security hardening |

Use the exact roadmap branch for planned work. Keep commits focused, imperative, and descriptive. Do not rewrite shared history without maintainer approval.

## Pull requests

Include summary, GP task ID, related issue (if one exists), implementation notes, verification commands and results, limitations, and follow-ups. Do not claim tests passed unless actually run. Require passing CI once available; avoid mandatory second-person review while no other maintainer is available. Prefer squash merges for a focused task history.

GP-002 will add the public root `CONTRIBUTING.md` and issue/PR templates. This planning guide does not replace those deliverables.
