# Database Schema

This section describes the database schema used in the application. The application uses MongoDB as its database.

> Note: This needs developed

## Collections

### Product Collection (`products`)

| Field                | Type        | Description                              |
|----------------------|-------------|------------------------------------------|
| `_id`                | ObjectId    | Unique identifier for the product        |
| `createdByUser`      | ObjectId    | ID of the user who created the product   |
| `productTitle`       | String      | Title of the product                     |
| `producttDescription`| String      | Description of the product               |
| `productSize`        | String      | Product size (S, M, L, XL, XXL etc.)     |

> See src/product/schemas/product.schema.ts for the complete object

### User Collection (`users`)

| Field             | Type        | Description                              |
|-------------------|-------------|------------------------------------------|
| `_id`             | ObjectId    | Unique identifier for the user           |
| `username`        | String      | Username                                 |
| `email`           | String      | Email address                            |
| `password`        | String      | Hashed password                          |
| `role`            | Enum        | User's role for RBAC                     |

