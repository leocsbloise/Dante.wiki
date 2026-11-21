# Tests

The suite is `tests/Dante.Server.Tests`. It hosts the API with `WebApplicationFactory` and replaces PostgreSQL with an in-memory SQLite database, so Docker is not required.

```bash
dotnet test Dante.slnx --configuration Release
```

Pull requests into `master` run that command on `ubuntu-latest` through [`.github/workflows/test.yml`](https://github.com/leocsbloise/Dante/blob/master/.github/workflows/test.yml). The workflow installs the .NET 10 SDK. A failing test fails the check.
