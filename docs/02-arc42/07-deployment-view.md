# 7. Deployment view

This section describes how the project is built and run. The repo has no production deployment, so the view covers the developer machine.

## Infrastructure

- **Developer machine:** the web app runs there with `dotnet run`.
- **SQL Server:** it runs in Docker from the separate docker-sqlserver repository, on the same machine, on `localhost` port 1433. It creates the `section_b` database and its tables.
- **Production:** Not applicable: no hosting target, Dockerfile, compose file or deploy pipeline is in this repo.
- **Automated pipelines:** Not applicable: there is no CI workflow in the repo.

See the [C4 deployment diagram](../03-c4-model/05-deployment.md).

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Development (local) | `http://localhost:5173` and `https://localhost:7207` | `EFBoilerplate/Properties/launchSettings.json` (`ASPNETCORE_ENVIRONMENT` is `Development`) |
| Any other environment | Not described in the repo | Outside Development, the app uses the exception handler and HSTS (see [§8](08-crosscutting-concepts.md)) |

## Build and run

Steps from the README, in order:

1. Install the .NET 10 SDK.
2. Start SQL Server from the docker-sqlserver repository. It creates the `section_b` database and its tables.
3. Create `appsettings.Development.json` in the project folder with the real connection string. The file is git-ignored and is not in the repo.
4. Install the template with `dotnet new install ./EFBoilerplate`, run in the folder that holds the cloned repo (as the README says).
5. Create a project with `dotnet new efmvc -n <Name>`, then run `dotnet run` in the project folder.
6. Open the product page at `http://localhost:5173/product`.

## Configuration

| Setting | Where it is set | Purpose |
|---------|-----------------|---------|
| `ConnectionStrings:DefaultConnection` | `EFBoilerplate/appsettings.json` (placeholder), `appsettings.Development.json` (real value, local only) | The SQL Server connection. |
| `ASPNETCORE_ENVIRONMENT` | `EFBoilerplate/Properties/launchSettings.json` | `Development` for the `http` and `https` profiles |
| `Logging:LogLevel` | `EFBoilerplate/appsettings.json` | Default `Information`, `Microsoft.AspNetCore` set to `Warning` |
| `AllowedHosts` | `EFBoilerplate/appsettings.json` | `*` (see [R-10](11-risks-and-technical-debt.md)) |

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `ConnectionStrings__DefaultConnection` | Optional override of `ConnectionStrings:DefaultConnection` (standard ASP.NET Core behaviour, inferred) | No. The app needs a connection string from a file or from this variable. |
| `ASPNETCORE_ENVIRONMENT` | Chooses the environment | No. The launch profiles set it to `Development`. |

Only names are listed here. Values are never written in these docs.

## Ports

| Profile | Address |
|---------|---------|
| `http` | `localhost` port 5173 |
| `https` | `localhost` port 7207, and also `localhost` port 5173 |

**Evidence:** `README.md`, `EFBoilerplate/Properties/launchSettings.json`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/Program.cs`, `.gitignore`
