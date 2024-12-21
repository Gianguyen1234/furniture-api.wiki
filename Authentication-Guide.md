
### Authentication Overview
The Furniture API requires authentication for certain endpoints. Authentication is handled using JSON Web Tokens (JWTs). A valid token must be included in the `Authorization` header of the request.


### 1. Register a User
- **URL**: `/api/auth/register`
- **Method**: POST
- **Description**: Register a new user.

#### Example Request
```bash
curl -X POST https://furniture-api-1-8h05.onrender.com/api/auth/register \
-H "Content-Type: application/json" \
-d '{
  "name": "Alice Smith",
  "email": "alicesmith@example.com",
  "password": "password123"
}'
```

#### Example Response
```json
{
  "message": "User registered successfully.",
  "user": {
    "_id": "676585aa7ffc5493ead3bbe9",
    "name": "Alice Smith",
    "email": "alicesmith@example.com"
  }
}
```

---

### 2. Login a User
- **URL**: `/api/auth/login`
- **Method**: POST
- **Description**: Authenticate a user and retrieve a JWT token.

#### Example Request
```bash
curl -X POST https://furniture-api-1-8h05.onrender.com/api/auth/login \
-H "Content-Type: application/json" \
-d '{
  "email": "alicesmith@example.com",
  "password": "password123"
}'
```

#### Example Response
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NzY1ODVhYTdmZmM1NDkzZWFkM2JiZTkiLCJpYXQiOjE2NzE2Nzg5NzIsImV4cCI6MTY3MTc2NTM3Mn0.abc123xyz456",
  "user": {
    "_id": "676585aa7ffc5493ead3bbe9",
    "name": "Alice Smith",
    "email": "alicesmith@example.com"
  }
}
```

---

### 3. Access Protected Endpoints
- **Description**: Include the JWT token in the `Authorization` header for protected routes.

#### Example Request
```bash
curl -X GET https://furniture-api-1-8h05.onrender.com/api/protected-route \
-H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NzY1ODVhYTdmZmM1NDkzZWFkM2JiZTkiLCJpYXQiOjE2NzE2Nzg5NzIsImV4cCI6MTY3MTc2NTM3Mn0.abc123xyz456"
```

#### Example Response
```json
{
  "message": "You have accessed a protected route.",
  "data": { ... }
}
```

---

## Notes
- Replace placeholder values in example requests with actual data.
- Ensure the API is running and accessible at the base URL.

