# 6. Runtime View

**Last updated:** 2026-12-05

Three scenarios from the product area. They follow the code in `EFBoilerplate/Controllers/ProductController.cs`.

## Scenario 1: list products

The user opens the product list. The action loads all rows with an async query.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as ProductController
    participant D as AppDbContext
    participant S as SQL Server
    participant V as Index view
    B->>C: GET /product
    C->>D: product.ToListAsync
    D->>S: SELECT from products
    S-->>D: rows
    D-->>C: list of Product
    C->>V: View with list
    V-->>B: HTML table
```

## Scenario 2: create a product, with a validation failure

The form posts back with an anti-forgery token. If a required field is missing, the form is shown again with the errors.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as ProductController
    participant M as ModelState
    participant D as AppDbContext
    participant S as SQL Server
    B->>C: POST /product/create with form and token
    C->>C: check anti-forgery token
    C->>M: bind Product and validate
    alt model is valid
        C->>D: product.Add and SaveChanges
        D->>S: INSERT into products
        S-->>D: done
        C-->>B: redirect to Index
    else model is invalid
        C-->>B: Create view with errors
    end
```

Note: the `Create` action binds the whole `Product` model, including `id`. See [§11](11-risks-and-technical-debt.md).

## Scenario 3: delete a product with confirmation

Delete is two steps. A GET shows a confirmation page. A POST performs the delete.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as ProductController
    participant D as AppDbContext
    participant S as SQL Server
    B->>C: GET /product/delete/5
    C->>D: product.FirstOrDefault
    D->>S: SELECT row with id 5
    S-->>D: row or nothing
    alt row found
        C-->>B: Delete confirmation view
        B->>C: POST /product/delete/5 with token
        C->>C: check anti-forgery token
        C->>D: product.Remove and SaveChanges
        D->>S: DELETE from products
        C-->>B: redirect to Index
    else no row
        C-->>B: 404 Not Found
    end
```

The URLs shown use the paths from the README. The default route template is controller, action, then optional id, with Home and Index as defaults. It is defined in `EFBoilerplate/Program.cs`.
