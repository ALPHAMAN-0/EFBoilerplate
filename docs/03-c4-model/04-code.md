# C4 Level 4: Code, core data model

This diagram shows the three entity classes that map to the database tables. It shows field names and types only. It is for developers who change the models or the schema.

```mermaid
classDiagram
    class Product {
        +int id
        +string name
        +string description
        +double price
        +int stock
        +string category
    }
    class Student {
        +int id
        +string name
        +string dept
        +float cgpa
    }
    class Employee {
        +int id
        +string email
        +string name
        +string designation
        +int age
        +int salary
    }
```

## Elements

| Element | Table | Source path | Notes |
|---------|-------|-------------|-------|
| Product | `products` | `EFBoilerplate/Models/Product.cs` | Used by the product pages. `name`, `price`, `stock` and `category` are required. `description` is optional. |
| Student | `students` | `EFBoilerplate/Models/Student.cs` | No pages yet. `name` and `dept` are required. `cgpa` is nullable. |
| Employee | `employees` | `EFBoilerplate/Models/Employee.cs` | No pages yet. `email`, `name`, `designation` and `salary` are required. `email` must be an email address. `age` is nullable. |

## Relationships

None. The three classes have no navigation properties and no foreign keys in the code. The relations are not known from this repo (the tables come from the external SQL scripts).

**Evidence:** `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/EF/AppDbContext.cs`
