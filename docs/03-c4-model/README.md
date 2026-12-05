# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels: from the whole system, down to its containers, components and classes. The diagrams here are the single source. The [arc42 pages](../02-arc42/README.md) link to them instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The deployable or runnable parts and how they talk to each other | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web Application | Developers |
| 4 | [Code](04-code.md) | The entity classes of the core data model | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run on a developer machine | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Notation rules:

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology in brackets.
3. Every diagram has a heading that says its level and scope.
4. Each diagram has at most about 15 elements.
5. The same names are used on every level, in arc42, in the ADRs and in the [RTM](../05-rtm/README.md).
6. Only what exists in the code or config is drawn. Where a shape comes from a platform rather than from this repo, its label is marked `(inferred)`.

## Names used on every page

| Name | Level | Type |
|------|-------|------|
| Developer | 1 | Person |
| Browser user | 1 | Person |
| EFBoilerplate | 1 | Software system |
| docker-sqlserver repository | 1 | External system |
| SQL Server database | 1 and 2 | Data store (external on Level 1, container on Level 2) |
| Project template | 2 | Container (`dotnet new` template package) |
| Web Application | 2 | Container (ASP.NET Core 10 MVC app) |
| Host and configuration, Product Controller, Home Controller, Razor Views, Data Context (AppDbContext), Models, Static Assets | 3 | Components of the Web Application |

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `.template.config/template.json`, `README.md`
