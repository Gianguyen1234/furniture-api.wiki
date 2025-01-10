# Furniture API Documentation

This document provides details on how to use the API endpoints for the Furniture API.

**Base URL**: `[furniture-api-i01f.onrender.com/](https://furniture-api-i01f.onrender.com/)`

## Product Routes Guide

### Product Endpoints Overview
The Furniture API includes endpoints to manage products. Below is the guide to using the product-related routes.

### 1. Create a Product
- **URL**: `/api/products`
- **Method**: POST
- **Description**: Create a new product.

#### Example Request
```bash
curl -X POST https://furniture-api-1-8h05.onrender.com/api/products \
-H "Content-Type: application/json" \
-d '{
  "name": "Elegant Table",
  "description": "A beautifully crafted wooden table.",
  "price": 299.99,
  "category": "6765759d7ffc5493ead3bbe5",
  "brand": "HomeStyle",
  "stock": 25,
  "images": ["url1", "url2"]
}'
```

#### Example Response
```json
{
  "_id": "676585aa7ffc5493ead3bbe9",
  "name": "Elegant Table",
  "description": "A beautifully crafted wooden table.",
  "price": 299.99,
  "category": "6765759d7ffc5493ead3bbe5",
  "brand": "HomeStyle",
  "stock": 25,
  "images": ["url1", "url2"],
  "createdAt": "2024-12-21T14:27:21.235Z",
  "updatedAt": "2024-12-21T14:27:21.235Z"
}
```

---

### 2. Get All Products
- **URL**: `/api/products`
- **Method**: GET
- **Description**: Retrieve all products.

#### Example Request
```bash
curl -X GET https://furniture-api-1-8h05.onrender.com/api/products
```

#### Example Response
```json
[
  {
    "_id": "676585aa7ffc5493ead3bbe9",
    "name": "Elegant Table",
    "description": "A beautifully crafted wooden table.",
    "price": 299.99,
    "category": "6765759d7ffc5493ead3bbe5",
    "brand": "HomeStyle",
    "stock": 25,
    "images": ["url1", "url2"]
  },
  { ... }
]
```

---

### 3. Get a Product by ID
- **URL**: `/api/products/:id`
- **Method**: GET
- **Description**: Retrieve a specific product by ID.

#### Example Request
```bash
curl -X GET https://furniture-api-1-8h05.onrender.com/api/products/676585aa7ffc5493ead3bbe9
```

#### Example Response
```json
{
  "_id": "676585aa7ffc5493ead3bbe9",
  "name": "Elegant Table",
  "description": "A beautifully crafted wooden table.",
  "price": 299.99,
  "category": "6765759d7ffc5493ead3bbe5",
  "brand": "HomeStyle",
  "stock": 25,
  "images": ["url1", "url2"]
}
```

---

### 4. Update a Product
- **URL**: `/api/products/:id`
- **Method**: PUT
- **Description**: Update an existing product.

#### Example Request
```bash
curl -X PUT https://furniture-api-1-8h05.onrender.com/api/products/676585aa7ffc5493ead3bbe9 \
-H "Content-Type: application/json" \
-d '{
  "name": "Updated Elegant Table",
  "price": 279.99
}'
```

#### Example Response
```json
{
  "_id": "676585aa7ffc5493ead3bbe9",
  "name": "Updated Elegant Table",
  "description": "A beautifully crafted wooden table.",
  "price": 279.99,
  "category": "6765759d7ffc5493ead3bbe5",
  "brand": "HomeStyle",
  "stock": 25,
  "images": ["url1", "url2"]
}
```

---

### 5. Delete a Product
- **URL**: `/api/products/:id`
- **Method**: DELETE
- **Description**: Delete a product by ID.

#### Example Request
```bash
curl -X DELETE https://furniture-api-1-8h05.onrender.com/api/products/676585aa7ffc5493ead3bbe9
```

#### Example Response
```json
{
  "message": "Product deleted successfully."
}
```

---

## Notes
- Replace placeholder values in example requests with actual data.
- Ensure the API is running and accessible at the base URL.

