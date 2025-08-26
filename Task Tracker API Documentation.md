# Task Tracker API Documentation

## Overview
The **Task Tracker API** is a RESTful API designed to help users manage tasks efficiently. It allows applications to create, retrieve, update, and delete tasks, making it ideal for to-do lists, project management tools, or productivity apps.

**Base URL:**  
```
https://api.tasktrackerlb.com/v1
```

---

## Authentication
All endpoints require API key authentication.

**Header:**
```
Authorization: Bearer YOUR_API_KEY
```

To get your API key, register an account at [Task Tracker LB](https://tasktrackerlb.com) and visit your developer dashboard.

---

## Endpoints

### 1. Create a Task
**POST** `/tasks`

**Description:**  
Creates a new task in the system.

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
```

**Request Body:**
```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "due_date": "2025-08-15",
  "priority": "high"
}
```

**Response:**
```json
{
  "id": "12345",
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "due_date": "2025-08-15",
  "priority": "high",
  "status": "pending",
  "created_at": "2025-08-14T10:15:30Z"
}
```

---

### 2. Get All Tasks
**GET** `/tasks`

**Description:**  
Retrieves all tasks for the authenticated user.

**Request Headers:**
```
Authorization: Bearer YOUR_API_KEY
```

**Response:**
```json
[
  {
    "id": "12345",
    "title": "Buy groceries",
    "description": "Milk, eggs, bread",
    "due_date": "2025-08-15",
    "priority": "high",
    "status": "pending"
  },
  {
    "id": "67890",
    "title": "Finish API documentation",
    "description": "Complete the Task Tracker API docs",
    "due_date": "2025-08-14",
    "priority": "medium",
    "status": "completed"
  }
]
```

---

### 3. Get a Single Task
**GET** `/tasks/{id}`

**Description:**  
Retrieves a specific task by ID.

**Request Headers:**
```
Authorization: Bearer YOUR_API_KEY
```

**Response:**
```json
{
  "id": "12345",
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "due_date": "2025-08-15",
  "priority": "high",
  "status": "pending"
}
```

---

### 4. Update a Task
**PUT** `/tasks/{id}`

**Description:**  
Updates details of an existing task.

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
```

**Request Body:**
```json
{
  "title": "Buy groceries and vegetables",
  "priority": "medium",
  "status": "pending"
}
```

**Response:**
```json
{
  "id": "12345",
  "title": "Buy groceries and vegetables",
  "description": "Milk, eggs, bread, tomatoes",
  "due_date": "2025-08-15",
  "priority": "medium",
  "status": "pending",
  "updated_at": "2025-08-14T12:00:00Z"
}
```

---

### 5. Delete a Task
**DELETE** `/tasks/{id}`

**Description:**  
Deletes a specific task from the system.

**Request Headers:**
```
Authorization: Bearer YOUR_API_KEY
```

**Response:**
```json
{
  "message": "Task deleted successfully."
}
```

---

## Error Handling
The API returns standard HTTP status codes along with error messages in JSON format.

**Example:**
```json
{
  "error": "Invalid API key."
}
```

| Status Code | Meaning |
|-------------|---------|
| 200 | OK - Request successful |
| 201 | Created - Resource successfully created |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Invalid API key |
| 404 | Not Found - Resource not found |
| 500 | Internal Server Error |

---

## Rate Limits
- **100 requests per minute** per API key.  
- Exceeding this limit returns status code **429** (Too Many Requests).

---

## Contact & Support
For technical support or inquiries, please email **support@tasktrackerlb.com** or visit our [Help Center](https://tasktrackerlb.com/help).