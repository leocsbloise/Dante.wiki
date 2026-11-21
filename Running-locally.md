# Running locally

You need the .NET 10 SDK and Docker.

```bash
copy .env.example .env
docker compose up -d
dotnet run --project src/Dante.Server
```

On macOS or Linux, use `cp .env.example .env`.

The process reads the first `.env` it finds by walking up from the working directory, then from the application base directory. A variable that is already set in the environment is left as it is. `.env` stays out of git. [`.env.example`](https://github.com/leocsbloise/Dante/blob/master/.env.example) lists the names.

`ConnectionStrings__Dante` and `Jwt__SigningKey` are required. The signing key must be at least 32 bytes. The process refuses to start when either value is missing.

On startup the server applies EF Core migrations, unless `Database__ApplyMigrations` is `false`, and then refreshes the bank catalog from BrasilAPI.

The development profile listens on `http://localhost:5259`. The HTTPS profile also listens on `https://localhost:7182`. In Development, the OpenAPI document is served at [http://localhost:5259/openapi/v1.json](http://localhost:5259/openapi/v1.json).

Postgres comes from [`docker-compose.yml`](https://github.com/leocsbloise/Dante/blob/master/docker-compose.yml): image `postgres:17-alpine`, database, user, password, and host port taken from `.env`.
