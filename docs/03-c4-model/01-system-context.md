# C4 Level 1: System Context, EFBoilerplate

This diagram shows the EFBoilerplate system as one box, the people who use it and the external systems it depends on. It is for everyone, including readers who have never seen the code.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Installs the template and creates projects from it"])
    visitor(["<b>Browser user</b><br/>[Person]<br/>Lists, adds, edits and deletes products"])
    sys["<b>EFBoilerplate</b><br/>[Software System]<br/>ASP.NET Core MVC template with product CRUD"]
    sql[("<b>SQL Server database</b><br/>[External System]<br/>Stores product, student and employee rows (section_b)")]
    dsql["<b>docker-sqlserver repository</b><br/>[External System]<br/>Holds the SQL scripts and Docker setup for the database"]

    dev -->|"Installs the template and creates projects using<br/>[dotnet CLI]"| sys
    visitor -->|"Uses the product pages in<br/>[HTTPS]"| sys
    sys -->|"Reads and writes rows using<br/>[SQL over TCP 1433]"| sql
    dsql -.->|"Creates the database and tables using<br/>[SQL scripts in Docker]"| sql

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,visitor c4person
    class sys c4system
    class sql,dsql c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Installs the template, creates a named project and runs it |
| Browser user | Person | Browser | Uses the product list, details, create, edit and delete pages |
| EFBoilerplate | Software system | ASP.NET Core 10 MVC, C# | The template and the web app it generates |
| SQL Server database | External system | SQL Server, in Docker | Stores the `products`, `students` and `employees` tables |
| docker-sqlserver repository | External system | Separate repository with SQL scripts and Docker files | Creates the database and its tables |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | EFBoilerplate | Installs the template and creates projects from it | `dotnet new install`, `dotnet new efmvc` |
| Browser user | EFBoilerplate | Uses the product pages | HTTPS (HTTP on port 5173 in development) |
| EFBoilerplate | SQL Server database | Reads and writes rows | SQL over TCP 1433, EF Core |
| docker-sqlserver repository | SQL Server database | Creates the database and its tables | SQL scripts, Docker (outside this repo) |

The app calls no other external web services or APIs. Authentication, email and payments are not in the code (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `.template.config/template.json`, `EFBoilerplate/Properties/launchSettings.json`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/EF/AppDbContext.cs`, `README.md`
