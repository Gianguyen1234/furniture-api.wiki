## API Endpoints

### Auth Routes
- **POST** `/api/auth/register` - Register a new user
  ```bash
  curl -X POST https://furniture-api-1-8h05.onrender.com/api/auth/register \
       -H "Content-Type: application/json" \
       -d '{"name":"John Doe","email":"john@example.com","password":"123456"}'
  ```
- **POST** `/api/auth/login` - Login a user
  ```bash
  curl -X POST https://furniture-api-1-8h05.onrender.com/api/auth/login \
       -H "Content-Type: application/json" \
       -d '{"email":"john@example.com","password":"123456"}'