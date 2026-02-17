# Bbrains Backend - API Documentation

## Table of Contents
1. [Overview](#overview)
2. [Base Configuration](#base-configuration)
3. [Authentication](#authentication)
4. [Response Format](#response-format)
5. [Error Handling](#error-handling)
6. [API Endpoints](#api-endpoints)
   - [Authentication](#authentication-endpoints)
   - [User Management](#user-management)
   - [Dashboard](#dashboard)
   - [Academic System](#academic-system)
   - [Marketplace](#marketplace)
   - [Wallet & Transactions](#wallet--transactions)
   - [Courses](#courses)
   - [Enrollments](#enrollments)
   - [Grades](#grades)
   - [XP & Levels](#xp--levels)
   - [Leaderboard](#leaderboard)
   - [Achievements](#achievements)
   - [Orders](#orders)
   - [Roles](#roles)
   - [Colleges](#colleges)
   - [Addresses](#addresses)
   - [Audit Logs](#audit-logs)

---

## Overview

Bbrains is a comprehensive learning management and gamification system that provides APIs for academic management, marketplace functionality, wallet transactions, and achievement tracking. The system uses role-based access control (RBAC) with four user types: student, teacher, admin, and staff.

---

## Base Configuration

- **Base URL:** `http://localhost:3000`
- **Protocol:** HTTP/HTTPS
- **Content-Type:** `application/json`
- **Authentication:** JWT-based authentication using HTTP-only cookies

---

## Authentication

The API uses JWT (JSON Web Token) for authentication. Tokens are stored in HTTP-only cookies named `token` for enhanced security.

### Authentication Flow
1. **Register** - Create a new user account
2. **Login** - Receive JWT token in HTTP-only cookie
3. **Protected Routes** - Include token automatically via cookie
4. **Logout** - Clear authentication cookie

### Authorization Roles
- **student** - Basic user access
- **teacher** - Can create assignments, grade submissions, manage courses
- **admin** - Full system access including user management
- **staff** - Limited administrative access

---

## Response Format

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": {
    // Response data
  }
}
```

### Error Response
```json
{
  "success": false,
  "message": "Error description",
  "errors": [
    {
      "field": "fieldName",
      "message": "Validation error message"
    }
  ]
}
```

### Paginated Response
```json
{
  "success": true,
  "message": "Success",
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

---

## Error Handling

### HTTP Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (not authenticated)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (duplicate resource)
- `500` - Internal Server Error

### Common Error Messages
- "Not authenticated" - Missing or invalid JWT token
- "You do not have permission to perform this action" - Insufficient role permissions
- "Validation failed" - Request body validation errors
- "User not found" - User doesn't exist
- "Invalid credentials" - Wrong email/password

---

## API Endpoints

### Authentication Endpoints

#### Register User
Creates a new user account with default student role.

**Endpoint:** `POST /register`

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "confirmpassword": "SecurePass123",
  "collegeId": 45
}
```

**Validation Rules:**
- `username`: 3-32 characters, alphanumeric with underscores only
- `email`: Valid email format, max 50 characters
- `password`: Minimum 8 characters
- `confirmpassword`: Must match password
- `collegeId`: Optional, defaults to 45

**Success Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "johndoe"
  }
}
```

**Error Responses:**
- `409` - "User already exists"
- `400` - Validation errors

---

#### Login
Authenticates user and returns JWT token in HTTP-only cookie.

**Endpoint:** `POST /login`

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Login successful"
}
```
*Note: JWT token is set in HTTP-only cookie. Response redirects to `/dashboard`.*

**Error Responses:**
- `401` - "Invalid credentials"
- `400` - Validation errors

---

#### Logout
Clears authentication cookie.

**Endpoint:** `POST /logout`

**Authentication:** Not required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Logged out successfully",
  "data": null
}
```

---

### User Management

#### Get Current User
Retrieves authenticated user's profile information.

**Endpoint:** `GET /user/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "johndoe",
    "email": "john@example.com",
    "type": "student",
    "collegeId": 45,
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Get User by Username
Retrieves user profile by username.

**Endpoint:** `GET /user/:username`

**Authentication:** Required

**Path Parameters:**
- `username` - User's username

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "johndoe",
    "email": "john@example.com",
    "type": "student",
    "userDetails": {
      "firstName": "John",
      "lastName": "Doe",
      "avatar": "https://example.com/avatar.jpg"
    }
  }
}
```

**Error Responses:**
- `404` - "User not found"

---

#### Search Users
Search for users by name.

**Endpoint:** `GET /user/search`

**Authentication:** Required

**Query Parameters:**
- `name` - Search term (required)

**Example:** `GET /user/search?name=john`

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "users": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "email": "john@example.com"
      }
    ]
  }
}
```

---

#### Get All Students
Retrieves list of all students.

**Endpoint:** `GET /user/students`

**Authentication:** Required (teacher, admin, staff only)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "students": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "email": "john@example.com",
        "type": "student"
      }
    ]
  }
}
```

---

#### Get Student by Username
Retrieves specific student details.

**Endpoint:** `GET /user/students/:username`

**Authentication:** Required (teacher, admin, staff only)

**Path Parameters:**
- `username` - Student's username

---

#### Get All Teachers
Retrieves list of all teachers.

**Endpoint:** `GET /user/teachers`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "teachers": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "username": "profsmith",
        "email": "smith@example.com",
        "type": "teacher"
      }
    ]
  }
}
```

---

#### Add Teacher
Creates a new teacher account.

**Endpoint:** `POST /user/teachers`

**Authentication:** Required (admin only)

**Request Body:**
```json
{
  "username": "profsmith",
  "email": "smith@example.com",
  "password": "SecurePass123",
  "firstName": "John",
  "lastName": "Smith",
  "collegeId": 45
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Teacher added successfully",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "profsmith"
  }
}
```

---

#### Update Teacher
Updates teacher information.

**Endpoint:** `PUT /user/teachers/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Teacher's user ID

**Request Body:**
```json
{
  "email": "newsmith@example.com",
  "firstName": "Jonathan",
  "lastName": "Smith"
}
```

---

#### Delete Teacher
Removes a teacher account.

**Endpoint:** `DELETE /user/teachers/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Teacher's user ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Teacher deleted successfully",
  "data": null
}
```

---

#### Update User
Updates user information.

**Endpoint:** `PUT /user/update/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - User ID to update

**Request Body:**
```json
{
  "email": "newemail@example.com",
  "username": "newusername"
}
```

---

#### Delete User
Removes a user account.

**Endpoint:** `DELETE /user/delete/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - User ID to delete

---

#### Daily Claim
Allows users to claim daily rewards.

**Endpoint:** `POST /user/claim-daily`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Daily reward claimed",
  "data": {
    "rewards": {
      "xp": 50,
      "coins": 100
    }
  }
}
```

**Error Responses:**
- `400` - "Daily reward already claimed in the last 24 hours"

---

#### Create User Details
Creates detailed profile information for user.

**Endpoint:** `POST /user/me/details`

**Authentication:** Required

**Request Body:**
```json
{
  "firstName": "John",
  "middlename": "Michael",
  "lastName": "Doe",
  "sex": "male",
  "dob": "2000-01-15",
  "phone": "+1234567890",
  "addressId": 1
}
```

**Validation Rules:**
- `sex`: Enum - "male", "female", "other"
- `dob`: Date format
- `phone`: Max 15 characters

**Success Response (201):**
```json
{
  "success": true,
  "message": "User details created successfully",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

---

#### Get My User Details
Retrieves authenticated user's detailed profile.

**Endpoint:** `GET /user/me/details`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "avatar": "https://example.com/avatar.jpg",
    "firstName": "John",
    "middlename": "Michael",
    "lastName": "Doe",
    "sex": "male",
    "dob": "2000-01-15",
    "phone": "+1234567890",
    "address": {
      "addressLine1": "123 Main St",
      "city": "New York",
      "country": "USA"
    }
  }
}
```

---

#### Update My User Details
Updates authenticated user's detailed profile.

**Endpoint:** `PUT /user/me/details`

**Authentication:** Required

**Request Body:**
```json
{
  "firstName": "Jonathan",
  "phone": "+1987654321"
}
```

---

#### Get User Details by ID
Retrieves another user's detailed profile.

**Endpoint:** `GET /user/:id/details`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - User ID

---

### Dashboard

#### Get Dashboard
Retrieves comprehensive dashboard data for authenticated user.

**Endpoint:** `GET /dashboard`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "username": "johndoe",
      "email": "john@example.com"
    },
    "stats": {
      "enrolledCourses": 5,
      "completedAssignments": 23,
      "totalXp": 1250,
      "level": 5
    },
    "recentActivity": [],
    "upcomingAssignments": [],
    "walletBalance": 500.00
  }
}
```

---

### Academic System

#### Create Assignment
Creates a new assignment for a course.

**Endpoint:** `POST /academic/assignments`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "title": "Midterm Project",
  "description": "Complete the web development project",
  "courseId": 1,
  "content": "Project requirements and guidelines...",
  "file": "https://example.com/assignment.pdf",
  "dueDate": "2024-03-15"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Assignment created successfully",
  "data": {
    "id": 1,
    "title": "Midterm Project",
    "courseId": 1,
    "dueDate": "2024-03-15T00:00:00.000Z"
  }
}
```

---

#### Get All Assignments
Retrieves list of assignments (filtered by user's courses).

**Endpoint:** `GET /academic/assignments`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "assignments": [
      {
        "id": 1,
        "title": "Midterm Project",
        "description": "Complete the web development project",
        "courseId": 1,
        "courseName": "Web Development 101",
        "dueDate": "2024-03-15T00:00:00.000Z",
        "createdAt": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

#### Get Assignment by ID
Retrieves specific assignment details.

**Endpoint:** `GET /academic/assignments/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Assignment ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "title": "Midterm Project",
    "description": "Complete the web development project",
    "content": "Project requirements...",
    "file": "https://example.com/assignment.pdf",
    "courseId": 1,
    "dueDate": "2024-03-15T00:00:00.000Z",
    "course": {
      "id": 1,
      "name": "Web Development 101"
    }
  }
}
```

---

#### Update Assignment
Updates assignment information.

**Endpoint:** `PUT /academic/assignments/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Assignment ID

**Request Body:**
```json
{
  "title": "Updated Midterm Project",
  "dueDate": "2024-03-20"
}
```

---

#### Delete Assignment
Deletes an assignment.

**Endpoint:** `DELETE /academic/assignments/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Assignment ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Assignment deleted successfully",
  "data": null
}
```

---

#### Submit Assignment
Submits a student's assignment solution.

**Endpoint:** `POST /academic/submissions`

**Authentication:** Required

**Request Body:**
```json
{
  "assignmentId": 1,
  "filePath": "https://storage.example.com/submissions/student123_assignment1.pdf"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Submission created successfully",
  "data": {
    "id": 1,
    "assignmentId": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "filePath": "https://storage.example.com/submissions/student123_assignment1.pdf",
    "submittedAt": "2024-03-10T14:30:00.000Z"
  }
}
```

---

#### Get Assignment Submissions
Retrieves all submissions for an assignment.

**Endpoint:** `GET /academic/submissions/:assignmentId`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `assignmentId` - Assignment ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "submissions": [
      {
        "id": 1,
        "assignmentId": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "filePath": "https://storage.example.com/submissions/file.pdf",
        "submittedAt": "2024-03-10T14:30:00.000Z"
      }
    ]
  }
}
```

---

#### Create Announcement
Creates a new announcement.

**Endpoint:** `POST /academic/announcements`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "title": "Important Notice",
  "description": "Classes will be postponed next week",
  "image": "https://example.com/announcement.jpg"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Announcement created successfully",
  "data": {
    "id": 1,
    "title": "Important Notice",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Get All Announcements
Retrieves list of announcements.

**Endpoint:** `GET /academic/announcements`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "announcements": [
      {
        "id": 1,
        "title": "Important Notice",
        "description": "Classes will be postponed next week",
        "image": "https://example.com/announcement.jpg",
        "createdAt": "2024-01-15T10:30:00.000Z",
        "user": {
          "username": "profsmith"
        }
      }
    ]
  }
}
```

---

#### Delete Announcement
Deletes an announcement.

**Endpoint:** `DELETE /academic/announcements/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Announcement ID

---

### Marketplace

#### Get All Products
Retrieves paginated list of marketplace products.

**Endpoint:** `GET /market/products`

**Authentication:** Required

**Query Parameters:**
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 10)

**Example:** `GET /market/products?page=1&limit=20`

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": [
    {
      "id": 1,
      "name": "Study Guide Bundle",
      "description": "Comprehensive study materials",
      "image": "https://example.com/product.jpg",
      "price": 29.99,
      "stock": 100,
      "creatorId": "550e8400-e29b-41d4-a716-446655440000",
      "creator": {
        "username": "profsmith"
      }
    }
  ]
}
```

---

#### Search Products
Searches products by name.

**Endpoint:** `GET /market/products/search`

**Authentication:** Required

**Query Parameters:**
- `q` - Search query (required)

**Example:** `GET /market/products/search?q=study`

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "products": [
      {
        "id": 1,
        "name": "Study Guide Bundle",
        "price": 29.99
      }
    ]
  }
}
```

---

#### Get Product by ID
Retrieves specific product details.

**Endpoint:** `GET /market/products/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Product ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "name": "Study Guide Bundle",
    "description": "Comprehensive study materials for all courses",
    "image": "https://example.com/product.jpg",
    "price": 29.99,
    "stock": 100,
    "creatorId": "550e8400-e29b-41d4-a716-446655440000",
    "creator": {
      "username": "profsmith",
      "email": "smith@example.com"
    },
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Create Product
Creates a new marketplace product.

**Endpoint:** `POST /market/products`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "name": "Study Guide Bundle",
  "description": "Comprehensive study materials",
  "image": "https://example.com/product.jpg",
  "price": 29.99,
  "stock": 100
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Product created successfully",
  "data": {
    "id": 1,
    "name": "Study Guide Bundle",
    "price": 29.99,
    "stock": 100
  }
}
```

---

#### Update Product
Updates product information.

**Endpoint:** `PUT /market/products/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Product ID

**Request Body:**
```json
{
  "price": 24.99,
  "stock": 150
}
```

---

#### Delete Product
Deletes a product.

**Endpoint:** `DELETE /market/products/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Product ID

---

#### Get Cart
Retrieves user's shopping cart.

**Endpoint:** `GET /market/cart`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "cart": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "productId": 1,
        "quantity": 2,
        "price": 29.99,
        "product": {
          "id": 1,
          "name": "Study Guide Bundle",
          "image": "https://example.com/product.jpg"
        }
      }
    ],
    "total": 59.98
  }
}
```

---

#### Add to Cart
Adds product to shopping cart.

**Endpoint:** `POST /market/cart`

**Authentication:** Required

**Request Body:**
```json
{
  "productId": 1,
  "quantity": 2
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Product added to cart",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "productId": 1,
    "quantity": 2,
    "price": 29.99
  }
}
```

**Error Responses:**
- `404` - "Product not found"
- `400` - "Insufficient stock"

---

#### Remove from Cart
Removes product from shopping cart.

**Endpoint:** `DELETE /market/cart/:productId`

**Authentication:** Required

**Path Parameters:**
- `productId` - Product ID to remove

**Success Response (200):**
```json
{
  "success": true,
  "message": "Product removed from cart",
  "data": null
}
```

---

#### Checkout
Processes cart checkout and creates order.

**Endpoint:** `POST /market/checkout`

**Authentication:** Required

**Request Body:**
```json
{
  "pin": "123456"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Checkout successful",
  "data": {
    "order": {
      "id": 1,
      "userId": "550e8400-e29b-41d4-a716-446655440000",
      "totalAmount": 59.98,
      "status": "pending",
      "orderDate": "2024-01-15T10:30:00.000Z"
    },
    "newBalance": 440.02
  }
}
```

**Error Responses:**
- `400` - "Wallet PIN required"
- `404` - "Wallet not configured"
- `401` - "Invalid Wallet PIN"
- `400` - "Cart is empty"
- `400` - "Insufficient wallet balance"

---

### Wallet & Transactions

#### Get My Wallet
Retrieves authenticated user's wallet details.

**Endpoint:** `GET /wallet/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "balance": 500.00
  }
}
```
*Note: PIN is excluded from response for security.*

---

#### Get Wallet Balance
Retrieves only the wallet balance.

**Endpoint:** `GET /wallet/balance`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "balance": 500.00
  }
}
```

---

#### Setup PIN
Sets up initial wallet PIN.

**Endpoint:** `POST /wallet/setup`

**Authentication:** Required

**Request Body:**
```json
{
  "pin": "123456"
}
```

**Validation Rules:**
- `pin`: Exactly 6 digits

**Success Response (201):**
```json
{
  "success": true,
  "message": "Wallet created and PIN set",
  "data": {
    "id": 1
  }
}
```

**Error Responses:**
- `400` - "PIN already set. Use change PIN endpoint."

---

#### Change PIN
Changes wallet PIN.

**Endpoint:** `PUT /wallet/pin`

**Authentication:** Required

**Request Body:**
```json
{
  "oldPin": "123456",
  "newPin": "654321"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "PIN changed successfully",
  "data": null
}
```

**Error Responses:**
- `401` - "Invalid old PIN"

---

#### Verify PIN
Verifies wallet PIN.

**Endpoint:** `POST /wallet/verify-pin`

**Authentication:** Required

**Request Body:**
```json
{
  "pin": "123456"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "PIN verified",
  "data": {
    "verified": true
  }
}
```

**Error Responses:**
- `401` - "Invalid PIN"

---

#### Transfer Funds
Transfers money to another wallet.

**Endpoint:** `POST /wallet/transfer`

**Authentication:** Required

**Request Body:**
```json
{
  "recipientWalletId": 2,
  "amount": 50.00,
  "note": "Payment for study materials",
  "pin": "123456"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Transfer successful",
  "data": {
    "senderTransaction": {
      "id": 1,
      "userId": "550e8400-e29b-41d4-a716-446655440000",
      "amount": -50.00,
      "type": "debit",
      "status": "success"
    },
    "recipientTransaction": {
      "id": 2,
      "userId": "recipient-user-id",
      "amount": 50.00,
      "type": "credit",
      "status": "success"
    }
  }
}
```

**Error Responses:**
- `404` - "Sender wallet not found"
- `401` - "Invalid PIN"
- `400` - "Insufficient balance"
- `404` - "Recipient wallet not found"
- `400` - "Cannot send to self"

---

#### Get Transaction History
Retrieves wallet transaction history.

**Endpoint:** `GET /wallet/history`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "history": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "transactionDate": "2024-01-15T10:30:00.000Z",
        "amount": -50.00,
        "type": "debit",
        "status": "success",
        "note": "Payment for study materials"
      }
    ]
  }
}
```

---

### Courses

#### Create Course
Creates a new course.

**Endpoint:** `POST /courses`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "name": "Web Development 101",
  "description": "Introduction to web development"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Course created successfully",
  "data": {
    "id": 1,
    "name": "Web Development 101",
    "description": "Introduction to web development"
  }
}
```

---

#### Get All Courses
Retrieves list of all courses.

**Endpoint:** `GET /courses`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "courses": [
      {
        "id": 1,
        "name": "Web Development 101",
        "description": "Introduction to web development"
      }
    ]
  }
}
```

---

#### Get Course by ID
Retrieves specific course details.

**Endpoint:** `GET /courses/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Course ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "name": "Web Development 101",
    "description": "Introduction to web development",
    "assignments": [],
    "enrollments": []
  }
}
```

---

#### Update Course
Updates course information.

**Endpoint:** `PUT /courses/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Course ID

**Request Body:**
```json
{
  "name": "Advanced Web Development",
  "description": "Advanced web development concepts"
}
```

---

#### Delete Course
Deletes a course.

**Endpoint:** `DELETE /courses/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Course ID

---

#### Get Course Students
Retrieves list of students enrolled in a course.

**Endpoint:** `GET /courses/:id/students`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Course ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "students": [
      {
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "enrolledAt": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

#### Get Course Assignments
Retrieves list of assignments for a course.

**Endpoint:** `GET /courses/:id/assignments`

**Authentication:** Required

**Path Parameters:**
- `id` - Course ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "assignments": [
      {
        "id": 1,
        "title": "Midterm Project",
        "dueDate": "2024-03-15T00:00:00.000Z"
      }
    ]
  }
}
```

---

### Enrollments

#### Enroll in Course
Enrolls user in a course.

**Endpoint:** `POST /enrollments`

**Authentication:** Required

**Request Body:**
```json
{
  "courseId": 1
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Enrolled successfully",
  "data": {
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "courseId": 1,
    "enrolledAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Get My Enrollments
Retrieves user's course enrollments.

**Endpoint:** `GET /enrollments/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "enrollments": [
      {
        "courseId": 1,
        "courseName": "Web Development 101",
        "enrolledAt": "2024-01-15T10:30:00.000Z",
        "grade": "A"
      }
    ]
  }
}
```

---

#### Get Course Enrollments
Retrieves all enrollments for a specific course.

**Endpoint:** `GET /enrollments/course/:courseId`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `courseId` - Course ID

---

#### Unenroll from Course
Removes user from a course.

**Endpoint:** `DELETE /enrollments/:userId/:courseId`

**Authentication:** Required

**Path Parameters:**
- `userId` - User ID
- `courseId` - Course ID

---

#### Update Enrollment Grade
Updates student's grade for a course.

**Endpoint:** `PUT /enrollments/:userId/:courseId/grade`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `userId` - User ID
- `courseId` - Course ID

**Request Body:**
```json
{
  "grade": "A"
}
```

---

### Grades

#### Grade Submission
Grades a student's assignment submission.

**Endpoint:** `POST /grades`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "assignmentId": 1,
  "grade": "A",
  "gradedBy": "profsmith"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Grade submitted successfully",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "assignmentId": 1,
    "grade": "A",
    "gradedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Get My Grades
Retrieves authenticated user's grades.

**Endpoint:** `GET /grades/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "grades": [
      {
        "id": 1,
        "assignmentId": 1,
        "assignmentTitle": "Midterm Project",
        "grade": "A",
        "gradedAt": "2024-01-15T10:30:00.000Z",
        "gradedBy": "profsmith"
      }
    ]
  }
}
```

---

#### Get Student Grades
Retrieves grades for a specific student.

**Endpoint:** `GET /grades/student/:userId`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `userId` - User ID

---

#### Update Grade
Updates an existing grade.

**Endpoint:** `PUT /grades/:id`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `id` - Grade ID

**Request Body:**
```json
{
  "grade": "A+"
}
```

---

#### Get Assignment Grades
Retrieves all grades for a specific assignment.

**Endpoint:** `GET /grades/assignment/:assignmentId`

**Authentication:** Required (teacher, admin only)

**Path Parameters:**
- `assignmentId` - Assignment ID

---

### XP & Levels

#### Get My XP
Retrieves authenticated user's XP and level.

**Endpoint:** `GET /xp/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "xp": 1250,
    "level": 5,
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Get User XP
Retrieves XP for a specific user.

**Endpoint:** `GET /xp/:userId`

**Authentication:** Required

**Path Parameters:**
- `userId` - User ID

---

#### Award XP
Awards XP to a user.

**Endpoint:** `POST /xp/award`

**Authentication:** Required (teacher, admin only)

**Request Body:**
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "xp": 100,
  "reason": "Excellent assignment submission"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "XP awarded successfully",
  "data": {
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "xp": 1350,
    "level": 5
  }
}
```

---

#### Get Levels
Retrieves all XP levels and requirements.

**Endpoint:** `GET /xp/levels`

**Authentication:** Not required (public)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "levels": [
      {
        "id": 1,
        "levelNumber": 1,
        "requiredXp": 0
      },
      {
        "id": 2,
        "levelNumber": 2,
        "requiredXp": 100
      }
    ]
  }
}
```

---

### Leaderboard

#### Get Leaderboard
Retrieves leaderboard rankings.

**Endpoint:** `GET /leaderboard`

**Authentication:** Required

**Query Parameters:**
- `category` - Leaderboard category: "weekly", "monthly", "allTime", "course" (default: "allTime")
- `limit` - Number of results (default: 10)

**Example:** `GET /leaderboard?category=weekly&limit=20`

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "leaderboard": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "score": 1250.00,
        "rank": 1,
        "category": "allTime"
      }
    ]
  }
}
```

---

#### Get My Leaderboard Position
Retrieves authenticated user's leaderboard position.

**Endpoint:** `GET /leaderboard/me`

**Authentication:** Required

**Query Parameters:**
- `category` - Leaderboard category (default: "allTime")

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "position": {
      "rank": 15,
      "score": 850.00,
      "category": "allTime"
    }
  }
}
```

---

#### Refresh Leaderboard
Recalculates leaderboard rankings.

**Endpoint:** `POST /leaderboard/refresh`

**Authentication:** Required (admin only)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Leaderboard refreshed successfully",
  "data": null
}
```

---

### Achievements

#### Get All Achievements
Retrieves list of all achievements.

**Endpoint:** `GET /achievements`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "achievements": [
      {
        "id": 1,
        "name": "First Steps",
        "description": "Complete your first assignment",
        "icon": "🏆",
        "requiredXp": 100,
        "category": "Academic"
      }
    ]
  }
}
```

---

#### Get Achievement by ID
Retrieves specific achievement details.

**Endpoint:** `GET /achievements/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Achievement ID

---

#### Get My Achievements
Retrieves authenticated user's unlocked achievements.

**Endpoint:** `GET /achievements/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "achievements": [
      {
        "achievementId": 1,
        "name": "First Steps",
        "description": "Complete your first assignment",
        "icon": "🏆",
        "unlockedAt": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

#### Get User Achievements
Retrieves achievements for a specific user.

**Endpoint:** `GET /achievements/user/:userId`

**Authentication:** Required

**Path Parameters:**
- `userId` - User ID

---

#### Create Achievement
Creates a new achievement.

**Endpoint:** `POST /achievements`

**Authentication:** Required (admin only)

**Request Body:**
```json
{
  "name": "Master Learner",
  "description": "Reach level 10",
  "icon": "🌟",
  "requiredXp": 1000,
  "category": "Progress"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Achievement created successfully",
  "data": {
    "id": 2,
    "name": "Master Learner",
    "requiredXp": 1000
  }
}
```

---

#### Update Achievement
Updates achievement information.

**Endpoint:** `PUT /achievements/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Achievement ID

**Request Body:**
```json
{
  "requiredXp": 1200
}
```

---

#### Delete Achievement
Deletes an achievement.

**Endpoint:** `DELETE /achievements/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Achievement ID

---

#### Manually Unlock Achievement
Manually unlocks an achievement for a user.

**Endpoint:** `POST /achievements/:id/unlock/:userId`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Achievement ID
- `userId` - User ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Achievement unlocked for user",
  "data": {
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "achievementId": 1,
    "unlockedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### Orders

#### Get My Orders
Retrieves authenticated user's order history.

**Endpoint:** `GET /orders/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "orders": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "status": "completed",
        "orderDate": "2024-01-15T10:30:00.000Z",
        "totalAmount": 59.98,
        "items": [
          {
            "productId": 1,
            "productName": "Study Guide Bundle",
            "quantity": 2,
            "price": 29.99
          }
        ]
      }
    ]
  }
}
```

---

#### Get All Orders
Retrieves all orders (admin view).

**Endpoint:** `GET /orders/all`

**Authentication:** Required (admin only)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "orders": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "username": "johndoe",
        "status": "pending",
        "totalAmount": 59.98,
        "orderDate": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

#### Get Order by ID
Retrieves specific order details.

**Endpoint:** `GET /orders/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Order ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "completed",
    "orderDate": "2024-01-15T10:30:00.000Z",
    "totalAmount": 59.98,
    "items": [
      {
        "id": 1,
        "orderId": 1,
        "productId": 1,
        "quantity": 2,
        "price": 29.99,
        "product": {
          "name": "Study Guide Bundle",
          "image": "https://example.com/product.jpg"
        }
      }
    ]
  }
}
```

---

#### Update Order Status
Updates order status.

**Endpoint:** `PUT /orders/:id/status`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Order ID

**Request Body:**
```json
{
  "status": "completed"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Order status updated",
  "data": {
    "id": 1,
    "status": "completed"
  }
}
```

---

### Roles

#### Create Role
Creates a new role.

**Endpoint:** `POST /roles`

**Authentication:** Required (admin only)

**Request Body:**
```json
{
  "name": "moderator",
  "description": "Can moderate content and users"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Role created successfully",
  "data": {
    "id": 1,
    "name": "moderator",
    "description": "Can moderate content and users"
  }
}
```

---

#### Get All Roles
Retrieves list of all roles.

**Endpoint:** `GET /roles`

**Authentication:** Required (admin only)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "roles": [
      {
        "id": 1,
        "name": "moderator",
        "description": "Can moderate content and users"
      }
    ]
  }
}
```

---

#### Update Role
Updates role information.

**Endpoint:** `PUT /roles/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Role ID

**Request Body:**
```json
{
  "description": "Updated description"
}
```

---

#### Delete Role
Deletes a role.

**Endpoint:** `DELETE /roles/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Role ID

---

#### Assign Role to User
Assigns a role to a user.

**Endpoint:** `POST /roles/users/:userId/assign`

**Authentication:** Required (admin only)

**Path Parameters:**
- `userId` - User ID

**Request Body:**
```json
{
  "roleId": 1
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Role assigned successfully",
  "data": {
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "roleId": 1,
    "assignedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Remove Role from User
Removes a role from a user.

**Endpoint:** `DELETE /roles/users/:userId/:roleId`

**Authentication:** Required (admin only)

**Path Parameters:**
- `userId` - User ID
- `roleId` - Role ID

---

#### Get User Roles
Retrieves roles assigned to a user.

**Endpoint:** `GET /roles/users/:userId`

**Authentication:** Required

**Path Parameters:**
- `userId` - User ID

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "roles": [
      {
        "roleId": 1,
        "roleName": "moderator",
        "assignedAt": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

### Colleges

#### Create College
Creates a new college.

**Endpoint:** `POST /colleges`

**Authentication:** Required (admin only)

**Request Body:**
```json
{
  "name": "State University",
  "email": "info@stateuniversity.edu",
  "regNo": "REG12345",
  "addressId": 1
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "College created successfully",
  "data": {
    "id": 1,
    "name": "State University",
    "email": "info@stateuniversity.edu",
    "regNo": "REG12345"
  }
}
```

---

#### Get All Colleges
Retrieves list of all colleges.

**Endpoint:** `GET /colleges`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "colleges": [
      {
        "id": 1,
        "name": "State University",
        "email": "info@stateuniversity.edu",
        "regNo": "REG12345"
      }
    ]
  }
}
```

---

#### Get College by ID
Retrieves specific college details.

**Endpoint:** `GET /colleges/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - College ID

---

#### Update College
Updates college information.

**Endpoint:** `PUT /colleges/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - College ID

**Request Body:**
```json
{
  "email": "contact@stateuniversity.edu"
}
```

---

#### Delete College
Deletes a college.

**Endpoint:** `DELETE /colleges/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - College ID

---

### Addresses

#### Create Address
Creates a new address.

**Endpoint:** `POST /addresses`

**Authentication:** Required

**Request Body:**
```json
{
  "addressLine1": "123 Main Street",
  "addressLine2": "Apt 4B",
  "city": "New York",
  "state": "NY",
  "postalCode": "10001",
  "country": "USA"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Address created successfully",
  "data": {
    "id": 1,
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "addressLine1": "123 Main Street",
    "city": "New York",
    "country": "USA"
  }
}
```

---

#### Get My Addresses
Retrieves authenticated user's addresses.

**Endpoint:** `GET /addresses/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "addresses": [
      {
        "id": 1,
        "addressLine1": "123 Main Street",
        "addressLine2": "Apt 4B",
        "city": "New York",
        "state": "NY",
        "postalCode": "10001",
        "country": "USA"
      }
    ]
  }
}
```

---

#### Update Address
Updates address information.

**Endpoint:** `PUT /addresses/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Address ID

**Request Body:**
```json
{
  "addressLine2": "Apt 5C"
}
```

---

#### Delete Address
Deletes an address.

**Endpoint:** `DELETE /addresses/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Address ID

---

### Transactions

#### Get My Transactions
Retrieves authenticated user's transaction history.

**Endpoint:** `GET /transactions/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "transactions": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "transactionDate": "2024-01-15T10:30:00.000Z",
        "amount": 50.00,
        "type": "credit",
        "status": "success",
        "note": "Daily reward"
      }
    ]
  }
}
```

---

#### Get User Transactions
Retrieves transactions for a specific user.

**Endpoint:** `GET /transactions/user/:userId`

**Authentication:** Required (admin only)

**Path Parameters:**
- `userId` - User ID

---

#### Get Transaction by ID
Retrieves specific transaction details.

**Endpoint:** `GET /transactions/:id`

**Authentication:** Required

**Path Parameters:**
- `id` - Transaction ID

---

### Audit Logs

#### Get My Logs
Retrieves authenticated user's audit logs.

**Endpoint:** `GET /logs/me`

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "logs": [
      {
        "id": 1,
        "userId": "550e8400-e29b-41d4-a716-446655440000",
        "category": "AUTH",
        "action": "LOGIN",
        "entity": "User",
        "entityId": "550e8400-e29b-41d4-a716-446655440000",
        "createdAt": "2024-01-15T10:30:00.000Z"
      }
    ]
  }
}
```

---

#### Get All Logs
Retrieves all audit logs (admin view).

**Endpoint:** `GET /logs`

**Authentication:** Required (admin only)

**Query Parameters:**
- `category` - Filter by category: "AUTH", "ACADEMIC", "MARKET", "FINANCE", "USER", "SYSTEM"
- `page` - Page number
- `limit` - Items per page

---

#### Get Log Stats
Retrieves audit log statistics.

**Endpoint:** `GET /logs/stats`

**Authentication:** Required (admin only)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "stats": {
      "total": 1000,
      "byCategory": {
        "AUTH": 300,
        "ACADEMIC": 400,
        "MARKET": 200,
        "FINANCE": 100
      }
    }
  }
}
```

---

#### Get Log by ID
Retrieves specific audit log details.

**Endpoint:** `GET /logs/:id`

**Authentication:** Required (admin only)

**Path Parameters:**
- `id` - Log ID

---

## Appendix

### Health Check

#### Check API Health
Verifies API is running.

**Endpoint:** `GET /health`

**Authentication:** Not required

**Success Response (200):**
```json
{
  "success": true,
  "message": "API is running",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

---

### Rate Limiting
The API implements rate limiting to prevent abuse. Specific limits depend on the endpoint and user role.

### CORS
Cross-Origin Resource Sharing (CORS) is configured to allow requests from authorized domains only.

### Security Headers
The API implements standard security headers including:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`

---

**Last Updated:** February 2026  
**Version:** 1.0.0
