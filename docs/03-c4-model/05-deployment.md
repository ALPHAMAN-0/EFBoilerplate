# C4 Deployment: developer machine

This supplementary diagram shows where the containers run. The repo has no production hosting. The app runs on a developer machine, and the database runs in Docker on the same machine.

```mermaid
flowchart TB
    browser(["<b>Browser user</b><br/>[Person]<br/>Uses the browser on the same machine"])
    subgraph devbox ["Developer machine [Deployment node: local machine]"]
        web["<b>Web Application</b><br/>[Container: ASP.NET Core 10]<br/>Started with dotnet run, on ports 5173 and 7207"]
        db[("<b>SQL Server database</b><br/>[Container: SQL Server in Docker]<br/>Port 1433 on localhost")]
    end

    browser -->|"Requests pages using<br/>[HTTP 5173 or HTTPS 7207]"| web
    web -->|"Reads and writes rows using<br/>[SQL over TCP 1433]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class browser c4person
    class web,db c4container
    style devbox fill:none,stroke:#444444
```

## Elements

| Element | Type | Where | Notes |
|---------|------|-------|-------|
| Web Application | Container | Developer machine | Started with `dotnet run` in the project folder. Environment is `Development` (`launchSettings.json`). |
| SQL Server database | Container | Developer machine, in Docker | Started from the docker-sqlserver repository. Not in this repo. |
| Browser user | Person | Developer machine | The browser opens `http://localhost:5173/product` |

## Production

Not applicable: the repo describes no production hosting, no Dockerfile and no deploy pipeline. Production hosting is unknown.

**Evidence:** `EFBoilerplate/Properties/launchSettings.json`, `EFBoilerplate/appsettings.json`, `README.md`
