# Contributing to BatchBeam

## Contents

- [Prerequisites](#prerequisites)
- [Getting started](#getting-started)
- [Git flow](#git-flow)
- [Branches](#branches)
- [Commits](#commits)
- [Pull requests](#pull-requests)
- [Code style](#code-style)
- [Tests](#tests)
- [Reporting issues](#reporting-issues)
- [License and CLA](#license-and-cla)

## Prerequisites

- Java 25
- Node.js 22
- Docker (for local PostgreSQL)
- Maven 3.9+

## Getting started

```bash
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
git remote add upstream https://github.com/batchbeam/<repo>.git
./mvnw clean verify -Dgroups='!local'
```

See [DEVELOPERS.md](DEVELOPERS.md) in each repo for full local setup.

## Git flow

![Git flow](./gitflow.png)

- `main` — production, tagged releases only (`v1.0.0`)
- `dev` — integration branch, all PRs target here, deploys to dev environment
- `feat/`, `fix/`, etc. — short-lived, branch from `dev`, merge back to `dev`
- `main` updated from `dev` on release via PR

## Branches

Branch from `dev`, target `dev` in your PR.

| Prefix | Use |
|---|---|
| `feat/` | New feature |
| `fix/` | Bug fix |
| `chore/` | Maintenance, dependencies |
| `docs/` | Documentation only |
| `refactor/` | Refactor without behaviour change |

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org):
```
feat: add audience preview endpoint
fix: handle null stripeCustomerId on plan enforcement
chore: bump springdoc to 2.8.9
```

One line, imperative mood, lowercase. No period at the end.

## Pull requests

- Fork the repo and branch from `dev` on your fork
- Keep your fork up to date: `git fetch upstream && git rebase upstream/dev`
- One PR per feature or fix
- PR title follows commit convention
- Link the issue: `Closes #N`
- Must pass CI before merge
- Squash merge to `dev`

## Code style

- Java — SonarLint clean, follow existing patterns
- TypeScript — ESLint clean
- No unused imports, no commented-out code
- Tests for all business logic

## Tests

- Unit tests — `./mvnw test`
- Integration tests require local Supabase, tagged `@Tag("local")`, excluded from CI
- New features must include tests

## Reporting issues

Use [GitHub Issues](https://github.com/batchbeam/.github/issues). Bug reports and feature requests have separate templates.

## License and CLA

The backend repos are licensed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).

Before your first PR can be merged, sign the [Contributor License Agreement](CLA.md) once. The CLA Assistant bot comments on the PR with a link.

The CLA lets BatchBeam keep offering the hosted service and relicense if needed, while you keep ownership of your work.
