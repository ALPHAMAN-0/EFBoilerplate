# 7. Deployment View

**Last updated:** 2026-12-05

## Summary

The repo has no production deployment. The template is run on a developer machine. There is no Dockerfile, no CI workflow and no hosting configuration in this repo. The SQL Server database runs in Docker from a separate repository (docker-sqlserver).

## Build and run

Setup steps from the README, in order:

1. Install the .NET 10 SDK.
2. Start SQL Server from the docker-sqlserver repository. It creates the `section_b` database and its tables.
3. Create a file named appsettings.Development.json in the project folder, with the real connection string. The file is git-ignored and is not in the repo.
4. Install the template with `dotnet new install` from the repo root.
5. Create a project with `dotnet new efmvc -n <Name>`, then run `dotnet run` in the project folder.

## Run-time settings

| Setting | Where it is set | Value or purpose |
|---------|-----------------|------------------|
| `ASPNETCORE_ENVIRONMENT` | `EFBoilerplate/Properties/launchSettings.json` | `Development` for the `http` and `https` profiles |
| `ConnectionStrings:DefaultConnection` | `EFBoilerplate/appsettings.json` (placeholder), local appsettings.Development.json (real value) | SQL Server connection. Can also be set as the environment variable `ConnectionStrings__DefaultConnection` (standard ASP.NET Core behaviour, inferred). |
| Logging levels | `EFBoilerplate/appsettings.json` | Default `Information`, `Microsoft.AspNetCore` set to `Warning` |
| `AllowedHosts` | `EFBoilerplate/appsettings.json` | `*` |

## Ports

| Profile | Address |
|---------|---------|
| `http` | localhost port 5173 |
| `https` | localhost port 7207, and also localhost port 5173 |

## Deployment diagram

```mermaid
flowchart LR
    Dev["Developer machine"] -->|"dotnet run"| App["ASP.NET Core app"]
    App -->|"localhost 1433"| SQL[("SQL Server container")]
    Compose["docker-sqlserver repo"] -.->|"starts container and scripts"| SQL
    Browser["Browser on same machine"] -->|"localhost 5173"| App
```

## Not applicable

- Production hosting: Not applicable: no hosting target is described in the repo.
- Container image for the app: Not applicable: no Dockerfile in the repo.
- Automated pipelines: Not applicable: no CI workflow in the repo.
