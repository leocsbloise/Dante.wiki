# Configuration

Values come from the environment. The local `.env` file is loaded at startup and is gitignored. See [[Running locally]].

| Variable | Role |
|---|---|
| `POSTGRES_USER` | User for the Compose Postgres service |
| `POSTGRES_PASSWORD` | Password for that service |
| `POSTGRES_DB` | Database name for that service |
| `POSTGRES_PORT` | Host port published by Compose. Default `5432`. |
| `ConnectionStrings__Dante` | API connection string. Required. |
| `Jwt__SigningKey` | HMAC key for access tokens. Required. At least 32 bytes. |
| `Jwt__Issuer` | Token issuer. Default `dante`. |
| `Jwt__Audience` | Token audience. Default `dante`. |
| `Jwt__LifetimeMinutes` | Access token lifetime. Default `60`. |
| `Database__ApplyMigrations` | Apply EF Core migrations on startup. Default `true`. |
| `Banks__CatalogUrl` | Base address of the bank catalog. Default `https://brasilapi.com.br/api/`. |
| `OTEL_SERVICE_NAME` | Trace resource name. Default `Dante`. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | When set, traces, metrics, and logs export over OTLP. |
| `OTEL_EXPORTER_OTLP_HEADERS` | Credentials for that endpoint. |

Leave the OTLP endpoint unset to keep telemetry in the process.

Example connection string:

```text
Host=localhost;Port=5432;Database=dante;Username=dante;Password=change-me
```
