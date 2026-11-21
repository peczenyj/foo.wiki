# foo

**foo** is a deliberately tiny Go HTTP service (`GET /foo` replies
`{"message":"bar"}`) that serves as a reference for good practices in a Go
service. The endpoint is trivial on purpose; the value is in the scaffolding
around it, which can be copied into real services.

## What it demonstrates

- **Interface-driven design**: the handler depends on a `Fooer` interface, not
  on its implementation.
- **Layered tests**, all with testify:
  - unit tests driving the handler with a **mockery**-generated mock,
  - an integration test with the real implementation behind a real HTTP server,
  - a **hurl** suite testing the built binary from the outside.
- **Configuration** from flags, with `FOO_*` environment variables as
  defaults: host, port, debug log level and JSON logs.
- **Graceful shutdown** and structured logging with `log/slog`.
- **Linters and formatters** through golangci-lint (`make lint`, `make fmt`).
- A small, static **Docker** image (distroless, non-root) and **GitHub
  Actions** CI covering lint, tests, stale mocks, vulnerabilities, hurl and a
  container smoke test.

## API

| Request | Response |
|---------|----------|
| `GET /foo` | `200` `{"message":"bar"}` |
| `GET /healthz` | `200` |
| any other path | `404` |
| another method on a known path | `405` |

## More

The [README](https://github.com/peczenyj/foo#readme) covers running,
configuration and development in detail.
