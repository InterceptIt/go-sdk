# Intercept Go SDK

Idiomatic Go instrumentation for [Intercept AI](https://github.com/InterceptIt) — capture traces, spans, and events from Go services with context-native propagation and minimal overhead.

> **Status:** Early stage. APIs and package layout are defined in [sdk-plan.md](sdk-plan.md). Implementation is in progress.

## Planned package

```text
github.com/intercept-ai/intercept-go
```

- Go 1.21+
- Context-first APIs
- Zero-allocation hot paths where practical
- Middleware and framework integrations

## Goals

| Goal | Description |
|------|-------------|
| Idiomatic Go | Follow Go conventions and interfaces |
| Context native | Propagate via `context.Context` |
| Concurrent safe | Goroutine-safe by design |
| Minimal deps | Prefer stdlib + essential packages |
| Fail soft | Never panic into host applications |

## Getting started (once published)

```bash
go get github.com/intercept-ai/intercept-go
```

Example shape (subject to change — see the plan):

```go
package main

import (
    "context"
    "github.com/intercept-ai/intercept-go"
)

func main() {
    intercept.Init(intercept.Config{
        APIKey: "int_...",
    })
    defer intercept.Shutdown(context.Background())

    // Instrument handlers / workers per sdk-plan.md
}
```

## Development

```bash
git clone https://github.com/InterceptIt/go-sdk.git
cd go-sdk
```

When modules land:

```bash
go test ./...
go vet ./...
```

Design details, package structure, and release plan: [sdk-plan.md](sdk-plan.md).

## Related repositories

| Repo | Role |
|------|------|
| [server](https://github.com/InterceptIt/server) | Backend API |
| [python-sdk](https://github.com/InterceptIt/python-sdk) | Python SDK |
| [ts-sdk](https://github.com/InterceptIt/ts-sdk) | TypeScript / JavaScript SDK |
| [dashboard](https://github.com/InterceptIt/dashboard) | Web UI |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE)
