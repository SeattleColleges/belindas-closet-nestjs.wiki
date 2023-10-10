# API Endpoints

This section provides a comprehensive list of the API endpoints available in the application, along with their descriptions.

## Product Controller (`/products`)

> **Note**: These endpoints need created using Controller & Service.

- `GET /products`: Fetch all products.
- `GET /products/find/:id`: Fetch a specific product by its ID.
- `POST /products/new`: Create a new product.
- `PUT /products/update/:id`: Update an existing product by its ID.
- `DELETE /products/remove/:id`: Delete a product by its ID.

## User Controller (`/user`)

> **Note**: These endpoints need created using Controller & Service.

- `POST /user/new`: Add a new user.
- `GET /user`: Fetch all users.
- `GET /user/find/:id`: Fetch a specific user by their ID.
- `GET /user/email/:email`: Fetch a user by their email.
- `PUT /user/update/:id`: Update an existing user by their ID.
- `DELETE /user/remove/:id1: Remove an existing user by their ID.

## Auth Controller (`/auth`)

> **Note**: These endpoints need created using Controller & Service.

- `GET  /auth/login`: Authenticate a user and return a JWT token.
- `POST /auth/signin`: Register a new user.
- `POST /auth/refresh-token`: Refresh an existing JWT token. (TBD)
- `POST /auth/logout`: Log out and invalidate the JWT token. (TBD)

