# Usage

## Starting the Application

After installation and configuration, start the application with the following command:

```bash
npm run start:dev
```

Your application should now be running at `http://localhost:3000`.



## API Endpoints

### Product Controller (/products)
- **Get All Products**: GET api/products
- **Find Product by ID**: GET api/products/find/:id
- **Add New Product**: POST api/products/new
- **Update Product by ID**: PUT api/products/update/:id
- **Delete Product by ID**: DELETE /products/remove/:id
- **Archive Product by ID**: PUT /products/archive/:id

### User Controller (/user)
- **Get All Users**: GET api/user
- **Get User by ID**: GET api/user/:id
- **Get User by Email**: GET api/user/email/:email
- **Update User**: PATCH api/user/update/:id

## Auth Controller (/auth)
- **Login**: POST api/auth/login
- **Sign-up**: POST api/auth/signup
- **Generate Key**: POST api/auth/key
- **Forgot Password**: POST api/auth/forgot-password
- **Refresh Token**: POST api/auth/refresh-token (TBD)
- **Logout**: POST api/auth/logout (TBD)

> To authenticate, use the api/auth/login endpoint to receive a JWT token. Include this token in the Authorization header for subsequent requests.
> Learn more at https://jwt.io/

### Examples Using Postman

#### Sign-up
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL `http://localhost:3000/api/auth/signup`.
4. Under Body, choose raw and JSON (application/json).
5. Enter the JSON data, e.g., {"name": "new_username", "email": "new_email", "password": "new_password", "role": "user_role"}.
6. Send the request.

#### Login
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL `http://localhost:3000/api/auth/login`.
4. Under Body, choose raw and JSON (application/json).
5. Enter the JSON data, e.g., {"email": "your_email", "password": "your_password"}.
6. Send the request.

### Fetching All Products
1. Open Postman.
2. Set the request type to GET.
3. Enter the URL `http://localhost:3000/api/products`.
4. This route is unguarded so it doesn't require AUTHORIZATION in the header
5. Send the request.

### Creating a New Activity
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL `http://localhost:3000/api/products/new`.
4. Under Headers, set Authorization to Bearer YOUR_JWT_TOKEN.
5. Under Body, choose raw and JSON (application/json).
6. Enter the JSON data, e.g., 

> This is currently under development SUBJECT TO CHANGE!

```JSON
{
    "productCreatorId": "64f6b79583e4cdccda1a02b2",
    "productTitle": "Sample Product",
    "productDescription": "description",
    "productCategory": "coat",
    "productImage": "https://ourCloudStorage.com/sample-event.photo.png",
    "productTags": ["Formal", "Interview", "Coat"],
}
```
7. Send the request.

