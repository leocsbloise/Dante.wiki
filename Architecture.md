# Architecture

The server is ASP.NET Core on .NET 10. PostgreSQL is the database. Each domain has its own project. `Dante.Server` is the composition root and the HTTP controllers.

| Project | Role |
|---|---|
| `Dante.Server` | Composition root and controllers |
| `Dante.Users` | Usernames, passwords, registration, and login |
| `Dante.Banks` | Bank catalog |
| `Dante.Accounts` | Accounts owned by a user |
| `Dante.Ledger` | Movements between two accounts |
| `Dante.Infrastructure` | PostgreSQL, BrasilAPI, hashing, JWT, exception translation, and telemetry |

Domain code holds entities, invariants, domain exceptions, and repository interfaces. It does not reference Entity Framework, HTTP, the database, or OpenTelemetry.

Application services apply use cases. They depend on interfaces and call domain rules. Each domain registers its services from that project: `AddUsers`, `AddAccounts`, `AddBanks`, `AddLedger`.

Repositories are the only code that talks to persistence or to an external source. Database access and the BrasilAPI client are both repositories. Their implementations live in `Dante.Infrastructure` and are registered from `AddDanteInfrastructure`.

Controllers are thin. They are discovered with `[ApiController]`. A controller calls a service and returns the result.

Domain exceptions are defined by the domain that owns the rule. Infrastructure translates persistence failures into those exceptions, such as a unique-index violation becoming `UsernameAlreadyInUseException`. `DomainExceptionHandler` maps domain exceptions to HTTP status codes.

## Data rules

An account belongs to one user and one bank. Deleting a user deletes that user's accounts and every ledger entry that uses them. Deleting an account deletes every ledger entry that debits or credits it, and leaves the user in place. A bank that still has accounts cannot be deleted.

## Banks

The catalog is filled from `https://brasilapi.com.br/api/banks/v1`. ISPB is the stable key. On startup, new banks are inserted, and changed names, COMPE codes, and logos are updated. Banks that disappear from the source stay in the database. The catalog URL can be overridden with `Banks__CatalogUrl`. The default base address is `https://brasilapi.com.br/api/`.

## Telemetry

OpenTelemetry traces, metrics, and logs share one provider per process, created at startup and disposed with the host.

Context propagation uses W3C Trace Context. An incoming request restores the caller's span from the `traceparent` header. An outgoing `HttpClient` call injects the active span. The bank catalog sync, which has no incoming request, uses a custom `Activity` from the `Dante` activity source.

`OTEL_SERVICE_NAME` overrides the default service name `Dante`. Logs emitted while a span is active include its trace id and span id. Passwords, tokens, connection strings, and signing keys are not logged and are not span attributes.

Entity Framework writes the command text only in Development, and only for a command that succeeds. Parameter values are not logged. A failed command is recorded at error by Entity Framework, with parameter placeholders, and Dante adds a child span whose status is Error. That span carries `db.system.name`, `db.namespace`, `db.operation.name`, `db.response.status_code` when PostgreSQL returned a SQL state, and `error.type`.

A domain exception is logged at warning with its status code and exception type, and the active span is tagged with `exception.type`. An unexpected exception is logged at error, the span status is set to Error, and the same tag is applied.

Traces, metrics, and logs are exported through OTLP only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set. Credentials for that endpoint stay in `OTEL_EXPORTER_OTLP_HEADERS`.
