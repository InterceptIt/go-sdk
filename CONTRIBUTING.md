# Contributing to Intercept Go SDK

Thanks for contributing to the Intercept Go SDK. This repository is early-stage; see [sdk-plan.md](sdk-plan.md) for the intended API, package layout, and release plan.

## Ways to contribute

- Report bugs or discuss design via [GitHub Issues](https://github.com/InterceptIt/go-sdk/issues)
- Help implement Phase 1 core instrumentation and middleware
- Improve the plan, examples, and docs
- Add tests and CI as the package takes shape

## Development setup

### Prerequisites

- Go 1.21+
- Git

### Clone

```bash
git clone https://github.com/InterceptIt/go-sdk.git
cd go-sdk
```

When a `go.mod` module exists (planned: `github.com/intercept-ai/intercept-go`):

```bash
go mod download
go test ./...
go vet ./...
```

Until packages land, treat [sdk-plan.md](sdk-plan.md) as the source of truth for structure and APIs.

## Making changes

1. Branch from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
2. Align new APIs with the plan’s design principles (idiomatic Go, context-first, minimal allocations).
3. Add tests for exported behavior.
4. Open a PR against `main`.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

Example: `feat: add trace context propagation helpers`.

## Quality checks

Once modules exist:

```bash
go test ./...
go vet ./...
gofmt -w .
```

## Pull requests

- Keep PRs focused; prefer landing core types and transport before broad integrations.
- Reference the relevant section of `sdk-plan.md` when proposing API changes.
- Link issues (`Fixes #123`).
- Do not commit secrets or credentials.

## Design principles (summary)

1. Accept interfaces, return structs
2. Make the zero value useful
3. Errors are values — don’t panic in library code
4. Context flows down (`context.Context` first)
5. Minimize dependencies

## Reporting security issues

Do not open a public issue for security vulnerabilities. Contact maintainers privately.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
