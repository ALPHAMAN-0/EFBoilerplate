# 6. Runtime view

This section follows three product scenarios through the code. The participants have the same names as in the [C4 Component view](../03-c4-model/03-component.md#web-application).

## Scenario 1: list products

The browser user opens the product list. The Index action loads all rows with an async query.

```mermaid
sequenceDiagram
    participant B as Browser user
    participant C as Product Controller
    participant D as Data Context (AppDbContext)
    participant S as SQL Server database
    participant V as Razor Views
    B->>C: GET /product
    C->>D: product.ToListAsync
    D->>S: SELECT from products
    S-->>D: rows
    D-->>C: list of Product
    C->>V: Index view with list
    V-->>B: HTML table
```

Source: `EFBoilerplate/Controllers/ProductController.cs` (`Index`), `EFBoilerplate/Views/Product/Index.cshtml`.

## Scenario 2: create a product, with a validation failure

The form posts back with an anti-forgery token. If a required field is missing, the form is shown again with the errors and no row is saved.

```mermaid
sequenceDiagram
    participant B as Browser user
    participant C as Product Controller
    participant M as Models
    participant D as Data Context (AppDbContext)
    participant S as SQL Server database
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

Source: `EFBoilerplate/Controllers/ProductController.cs` (`Create`), `EFBoilerplate/Models/Product.cs`.

Note: the `Create` action binds the whole `Product` model, including `id`. See [R-01 in §11](11-risks-and-technical-debt.md).

## Scenario 3: delete a product with confirmation

Delete is two steps. A GET shows a confirmation page. A POST performs the delete. If the row is missing, the app returns 404.

```mermaid
sequenceDiagram
    participant B as Browser user
    participant C as Product Controller
    participant D as Data Context (AppDbContext)
    participant S as SQL Server database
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

Source: `EFBoilerplate/Controllers/ProductController.cs` (`Delete`, `DeleteConfirmed`), `EFBoilerplate/Views/Product/Delete.cshtml`.

**Evidence:** `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Views/Product/Index.cshtml`, `EFBoilerplate/Views/Product/Delete.cshtml`, `EFBoilerplate/Program.cs`
