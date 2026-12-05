# C4 Level 2: Container, EFBoilerplate

This diagram zooms into the EFBoilerplate system. It shows the three runnable or storable parts: the project template, the generated Web Application and the SQL Server database. It is for technical readers.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    visitor(["<b>Browser user</b><br/>[Person]"])
    dsql["<b>docker-sqlserver repository</b><br/>[External System]"]
    subgraph boundary ["EFBoilerplate [Software System]"]
        tpl["<b>Project template</b><br/>[Container: dotnet new template]<br/>Copies the project and renames it"]
        web["<b>Web Application</b><br/>[Container: ASP.NET Core 10 MVC, C#]<br/>Serves the product pages and reads and writes products"]
        db[("<b>SQL Server database</b><br/>[Container: SQL Server in Docker]<br/>section_b: products, students, employees")]
    end

    dev -->|"Installs the template and creates projects using<br/>[dotnet CLI]"| tpl
    tpl -.->|"Generates a renamed copy of the project<br/>[file copy]"| web
    visitor -->|"Uses the product pages in<br/>[HTTPS port 7207, HTTP port 5173]"| web
    web -->|"Reads and writes rows using<br/>[EF Core over SQL TCP 1433]"| db
    dsql -.->|"Creates the tables using<br/>[SQL scripts]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,visitor c4person
    class tpl,web,db c4container
    class dsql c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Creates and runs projects |
| Browser user | Person | Browser | Uses the product pages |
| Project template | Container | `dotnet new` template, `.template.config/template.json` | Packages the repo so `dotnet new efmvc` creates a renamed project |
| Web Application | Container | ASP.NET Core 10 MVC, C#, Razor views | Serves the product pages and the home and privacy pages, and reads and writes product rows |
| SQL Server database | Container | SQL Server in Docker | Stores the three tables. The database `section_b` is created by the separate docker-sqlserver setup |
| docker-sqlserver repository | External system | SQL scripts and Docker files | Creates the database and its tables |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Project template | Installs the template and creates a project | `dotnet new install`, `dotnet new efmvc -n <Name>` |
| Project template | Web Application | Generates a renamed copy of the project | File copy with name replacement (the copy is a new project) |
| Browser user | Web Application | Uses the product pages | HTTPS on port 7207, HTTP on port 5173 (`launchSettings.json`) |
| Web Application | SQL Server database | Reads and writes product, student and employee rows | EF Core over SQL, TCP port 1433 |
| docker-sqlserver repository | SQL Server database | Creates the database and tables | SQL scripts (outside this repo) |

## Notes

- The Web Application is the only container that runs the app code. The template and the database are not run by this repo.
- Connection settings come from configuration (`ConnectionStrings:DefaultConnection`). The value is not in this document.

For the inside of the Web Application see [C4 Level 3](03-component.md).

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/Properties/launchSettings.json`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/EF/AppDbContext.cs`, `.template.config/template.json`
