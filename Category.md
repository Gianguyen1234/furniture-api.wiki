# Category Guide API Documentation

This document provides details on how to use the Category endpoints for the Furniture API.

**Base URL**: `https://furniture-api-1-8h05.onrender.com/`

## Endpoints

### 1. Get All Categories
- **URL**: `/api/categories`
- **Method**: GET
- **Description**: Fetch all available categories.

#### Example Request
```bash
curl -X GET https://furniture-api-1-8h05.onrender.com/api/categories
```

#### Example Response
```json
[
  {
    "_id": "6765754a7ffc5493ead3bbe0",
    "name": "Tables",
    "description": "Furniture for dining or work",
    "createdAt": "2024-12-20T13:46:50.204Z",
    "__v": 0
  },
  {
    "_id": "6765759d7ffc5493ead3bbe5",
    "name": "Chairs",
    "description": "Various types of chairs for home and office.",
    "createdAt": "2024-12-20T13:48:13.652Z",
    "__v": 0
  }
]
```

---

### 2. Get a Category by ID
- **URL**: `/api/categories/:id`
- **Method**: GET
- **Description**: Fetch details of a specific category by its ID.

#### Example Request
```bash
curl -X GET https://furniture-api-1-8h05.onrender.com/api/categories/6765754a7ffc5493ead3bbe0
```

#### Example Response
```json
{
  "_id": "6765754a7ffc5493ead3bbe0",
  "name": "Tables",
  "description": "Furniture for dining or work",
  "createdAt": "2024-12-20T13:46:50.204Z",
  "__v": 0
}
```

---

### 3. Create a New Category
- **URL**: `/api/categories`
- **Method**: POST
- **Description**: Add a new category to the database.

#### Example Request
```bash
curl -X POST https://furniture-api-1-8h05.onrender.com/api/categories \
-H "Content-Type: application/json" \
-d '{
  "name": "Sofas",
  "description": "Comfortable seating options for your living room."
}'
```

#### Example Response
```json
{
  "_id": "676575aa7ffc5493ead3bbe8",
  "name": "Sofas",
  "description": "Comfortable seating options for your living room.",
  "createdAt": "2024-12-21T13:48:26.360Z",
  "__v": 0
}
```

---

### 4. Update a Category
- **URL**: `/api/categories/:id`
- **Method**: PUT
- **Description**: Update the details of an existing category.

#### Example Request
```bash
curl -X PUT https://furniture-api-1-8h05.onrender.com/api/categories/6765754a7ffc5493ead3bbe0 \
-H "Content-Type: application/json" \
-d '{
  "name": "Dining Tables",
  "description": "Updated description for dining tables."
}'
```

#### Example Response
```json
{
  "_id": "6765754a7ffc5493ead3bbe0",
  "name": "Dining Tables",
  "description": "Updated description for dining tables.",
  "createdAt": "2024-12-20T13:46:50.204Z",
  "__v": 0
}
```

---

### 5. Delete a Category
- **URL**: `/api/categories/:id`
- **Method**: DELETE
- **Description**: Remove a category from the database.

#### Example Request
```bash
curl -X DELETE https://furniture-api-1-8h05.onrender.com/api/categories/6765754a7ffc5493ead3bbe0
```

#### Example Response
```json
{
  "message": "Category deleted successfully."
}
```

---

## Notes
- Replace `:id` with the actual category ID in the requests.
- Ensure the API is running and accessible at the base URL.

