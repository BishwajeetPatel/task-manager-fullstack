

# Task Manager API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication
All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

---

## Endpoints

### 1. Authentication Endpoints

#### 1.1 Register User
**POST** `/auth/register`

Create a new user account.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Validation Rules:**
- `name`: Required, 2-50 characters
- `email`: Required, valid email format, unique
- `password`: Required, minimum 6 characters

**Success Response (201 Created):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "65abc123def456789",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Validation errors or user already exists
- `500 Internal Server Error`: Server error

---

#### 1.2 Login User
**POST** `/auth/login`

Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "65abc123def456789",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Missing email or password
- `401 Unauthorized`: Invalid credentials
- `500 Internal Server Error`: Server error

---

#### 1.3 Get User Profile
**GET** `/auth/profile`

Get logged-in user's profile information.

**Headers:**
```
Authorization: Bearer <token>
```

**Success Response (200 OK):**
```json
{
  "id": "65abc123def456789",
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Error Responses:**
- `401 Unauthorized`: No token, invalid token, or token expired
- `500 Internal Server Error`: Server error

---

### 2. Task Endpoints

All task endpoints require authentication.

#### 2.1 Get All Tasks
**GET** `/tasks`

Retrieve all tasks for the authenticated user, sorted by creation date (newest first).

**Headers:**
```
Authorization: Bearer <token>
```

**Success Response (200 OK):**
```json
[
  {
    "_id": "65abc123def456789",
    "title": "Complete project documentation",
    "description": "Write comprehensive README and API docs",
    "status": "pending",
    "user": "65abc123def456780",
    "createdAt": "2025-01-15T10:30:00.000Z",
    "updatedAt": "2025-01-15T10:30:00.000Z"
  },
  {
    "_id": "65abc123def456790",
    "title": "Review code changes",
    "description": "Review pull requests from team members",
    "status": "completed",
    "user": "65abc123def456780",
    "createdAt": "2025-01-14T09:20:00.000Z",
    "updatedAt": "2025-01-15T11:45:00.000Z"
  }
]
```

**Error Responses:**
- `401 Unauthorized`: Authentication required
- `500 Internal Server Error`: Server error

---

#### 2.2 Get Single Task
**GET** `/tasks/:id`

Retrieve a specific task by ID (must belong to authenticated user).

**URL Parameters:**
- `id`: Task ID (MongoDB ObjectId)

**Headers:**
```
Authorization: Bearer <token>
```

**Success Response (200 OK):**
```json
{
  "_id": "65abc123def456789",
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "status": "pending",
  "user": "65abc123def456780",
  "createdAt": "2025-01-15T10:30:00.000Z",
  "updatedAt": "2025-01-15T10:30:00.000Z"
}
```

**Error Responses:**
- `401 Unauthorized`: Authentication required
- `404 Not Found`: Task not found or doesn't belong to user
- `500 Internal Server Error`: Server error

---

#### 2.3 Create Task
**POST** `/tasks`

Create a new task.

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "status": "pending"
}
```

**Validation Rules:**
- `title`: Required, 3-100 characters
- `description`: Required, max 500 characters
- `status`: Optional, enum: ["pending", "completed"], default: "pending"

**Success Response (201 Created):**
```json
{
  "_id": "65abc123def456789",
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "status": "pending",
  "user": "65abc123def456780",
  "createdAt": "2025-01-15T10:30:00.000Z",
  "updatedAt": "2025-01-15T10:30:00.000Z"
}
```

**Error Responses:**
- `400 Bad Request`: Validation errors
- `401 Unauthorized`: Authentication required
- `500 Internal Server Error`: Server error

---

#### 2.4 Update Task
**PUT** `/tasks/:id`

Update an existing task (must belong to authenticated user).

**URL Parameters:**
- `id`: Task ID (MongoDB ObjectId)

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body (all fields optional):**
```json
{
  "title": "Updated task title",
  "description": "Updated description",
  "status": "completed"
}
```

**Success Response (200 OK):**
```json
{
  "_id": "65abc123def456789",
  "title": "Updated task title",
  "description": "Updated description",
  "status": "completed",
  "user": "65abc123def456780",
  "createdAt": "2025-01-15T10:30:00.000Z",
  "updatedAt": "2025-01-15T12:45:00.000Z"
}
```

**Error Responses:**
- `400 Bad Request`: Validation errors
- `401 Unauthorized`: Authentication required
- `404 Not Found`: Task not found or doesn't belong to user
- `500 Internal Server Error`: Server error

---

#### 2.5 Delete Task
**DELETE** `/tasks/:id`

Delete a task (must belong to authenticated user).

**URL Parameters:**
- `id`: Task ID (MongoDB ObjectId)

**Headers:**
```
Authorization: Bearer <token>
```

**Success Response (200 OK):**
```json
{
  "message": "Task deleted successfully",
  "id": "65abc123def456789"
}
```

**Error Responses:**
- `401 Unauthorized`: Authentication required
- `404 Not Found`: Task not found or doesn't belong to user
- `500 Internal Server Error`: Server error

---

## Status Codes Summary

| Code | Description |
|------|-------------|
| 200 | OK - Request successful |
| 201 | Created - Resource created successfully |
| 400 | Bad Request - Validation error or invalid data |
| 401 | Unauthorized - Authentication required or invalid token |
| 404 | Not Found - Resource not found |
| 500 | Internal Server Error - Server error |

---

## Error Response Format

All error responses follow this structure:
```json
{
  "message": "Error description here"
}
```

---

## JWT Token Details

- **Algorithm**: HS256
- **Expiration**: 30 days
- **Payload Structure**:
```json
{
  "userId": "65abc123def456780",
  "iat": 1642234567,
  "exp": 1644826567
}
```

---

## Testing with cURL

### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Tasks (with authentication)
```bash
curl -X GET http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Create Task
```bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New task",
    "description": "Task description",
    "status": "pending"
  }'
```

---

## Rate Limiting (Future Enhancement)

Currently no rate limiting is implemented, but for production, consider:
- 100 requests per 15 minutes per IP
- 1000 requests per hour per authenticated user
- Use Redis for distributed rate limiting

---

## Notes

1. All timestamps are in ISO 8601 format (UTC)
2. MongoDB ObjectIds are 24-character hexadecimal strings
3. Passwords are hashed with bcrypt (10 salt rounds)
4. Tokens expire after 30 days and must be refreshed
5. CORS is enabled for all origins (restrict in production)
6. All text fields are trimmed of whitespace
7. Email addresses are stored in lowercase