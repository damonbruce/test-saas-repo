# API Specification

## Overview

This document defines all API endpoints, request/response formats, authentication requirements, and error handling for the application.

### Base Configuration
| Setting | Value |
|---------|-------|
| Base URL (Development) | `http://localhost:3001/api` |
| Base URL (Staging) | `https://staging-api.[domain].com/api` |
| Base URL (Production) | `https://api.[domain].com/api` |
| Current API Version | v1 |
| Full Base Path | `/api/v1` |

### Content Types
| Type | Value |
|------|-------|
| Request Content-Type | `application/json` |
| Response Content-Type | `application/json` |
| File Upload Content-Type | `multipart/form-data` |

---

## Authentication

### Authentication Method
[JWT Bearer Token / Session Cookie / API Key / OAuth 2.0]

### JWT Configuration (if applicable)
| Setting | Value |
|---------|-------|
| Algorithm | HS256 / RS256 |
| Access Token Expiry | [15 minutes - 1 hour] |
| Refresh Token Expiry | [7-30 days] |
| Token Location | Authorization Header |
| Token Format | `Bearer <token>` |

### Authentication Header
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### JWT Payload Structure
```typescript
interface JWTPayload {
  sub: string;        // User ID
  email: string;      // User email
  role: string;       // User role
  iat: number;        // Issued at
  exp: number;        // Expiration
  jti: string;        // JWT ID (for revocation)
}
```

---

## Standard Response Formats

### Success Response (Single Resource)
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

### Success Response (Collection with Pagination)
```json
{
  "success": true,
  "data": [
    { "id": "...", "name": "..." },
    { "id": "...", "name": "..." }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8,
      "hasNextPage": true,
      "hasPrevPage": false
    }
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "details": [
      {
        "field": "email",
        "message": "Email is required",
        "code": "required"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters",
        "code": "min_length"
      }
    ],
    "requestId": "req_abc123xyz"
  }
}
```

---

## Error Codes Reference

### HTTP Status Codes
| Status | Name | When to Use |
|--------|------|-------------|
| 200 | OK | Successful GET, PUT, PATCH, DELETE |
| 201 | Created | Successful POST creating new resource |
| 204 | No Content | Successful DELETE with no response body |
| 400 | Bad Request | Validation errors, malformed request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Valid auth but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource conflict (duplicate, etc.) |
| 422 | Unprocessable Entity | Semantic errors in request |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Server temporarily unavailable |

### Application Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Request validation failed |
| `INVALID_JSON` | 400 | Malformed JSON body |
| `MISSING_FIELD` | 400 | Required field missing |
| `INVALID_FORMAT` | 400 | Field format invalid |
| `UNAUTHORIZED` | 401 | Not authenticated |
| `INVALID_TOKEN` | 401 | Token invalid or expired |
| `TOKEN_EXPIRED` | 401 | Token has expired |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `USER_NOT_FOUND` | 404 | User not found |
| `ALREADY_EXISTS` | 409 | Resource already exists |
| `EMAIL_IN_USE` | 409 | Email already registered |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `DATABASE_ERROR` | 500 | Database operation failed |
| `EXTERNAL_SERVICE_ERROR` | 502 | Third-party service failed |

---

## Pagination

### Query Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number (1-indexed) |
| `limit` | integer | 20 | Items per page (max: 100) |
| `sort` | string | `-createdAt` | Sort field and order |

### Sort Parameter Format
```
?sort=fieldName        # Ascending
?sort=-fieldName       # Descending
?sort=field1,-field2   # Multiple fields
```

### Pagination Response
```typescript
interface PaginationMeta {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
}
```

---

## Filtering & Search

### Filter Query Parameters
```
?status=active                    # Exact match
?status[]=active&status[]=pending # Multiple values (OR)
?createdAt[gte]=2024-01-01        # Greater than or equal
?createdAt[lte]=2024-12-31        # Less than or equal
?name[contains]=john              # Contains (case-insensitive)
?name[startsWith]=jo              # Starts with
```

### Search Parameter
```
?q=search+term                    # Full-text search
```

### Supported Filter Operators
| Operator | Description | Example |
|----------|-------------|---------|
| (none) | Exact match | `?status=active` |
| `[gte]` | Greater than or equal | `?price[gte]=100` |
| `[gt]` | Greater than | `?price[gt]=100` |
| `[lte]` | Less than or equal | `?price[lte]=500` |
| `[lt]` | Less than | `?price[lt]=500` |
| `[contains]` | Contains substring | `?name[contains]=john` |
| `[startsWith]` | Starts with | `?name[startsWith]=jo` |
| `[endsWith]` | Ends with | `?email[endsWith]=@gmail.com` |
| `[in]` | In array | `?status[in]=active,pending` |
| `[nin]` | Not in array | `?status[nin]=deleted` |

---

## Rate Limiting

### Rate Limit Configuration
| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| General API | 100 requests | 1 minute |
| Authentication | 10 requests | 15 minutes |
| Password Reset | 5 requests | 1 hour |
| File Upload | 20 requests | 1 hour |
| Search | 30 requests | 1 minute |

### Rate Limit Headers
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

### Rate Limit Exceeded Response
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Please try again in 45 seconds.",
    "retryAfter": 45
  }
}
```

---

## API Endpoints

### Health Check
```
GET /health
```
**Authentication:** None

**Response:**
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "services": {
    "database": "connected",
    "cache": "connected"
  }
}
```

---

### Authentication Endpoints

#### Register User
```
POST /api/v1/auth/register
```
**Authentication:** None  
**Rate Limit:** 10/15min  
**Condition:** Only if self-signup is enabled

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe",
  "acceptTerms": true
}
```

**Validation Rules:**
| Field | Rules |
|-------|-------|
| email | Required, valid email, max 255 chars |
| password | Required, min 8 chars, complexity requirements |
| firstName | Required, min 1, max 50 chars |
| lastName | Required, min 1, max 50 chars |
| acceptTerms | Required, must be true |

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user",
      "emailVerified": false
    },
    "message": "Registration successful. Please verify your email."
  }
}
```

**Error Responses:**
- `400` - Validation error
- `409` - Email already in use

---

#### Login
```
POST /api/v1/auth/login
```
**Authentication:** None  
**Rate Limit:** 10/15min

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "rememberMe": false
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIs...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
      "expiresIn": 900
    }
  }
}
```

**Error Responses:**
- `400` - Validation error
- `401` - Invalid credentials
- `403` - Account suspended/banned
- `423` - Account locked (too many failed attempts)

---

#### Refresh Token
```
POST /api/v1/auth/refresh
```
**Authentication:** None (uses refresh token)

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900
  }
}
```

---

#### Logout
```
POST /api/v1/auth/logout
```
**Authentication:** Required

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "allDevices": false
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Logged out successfully"
  }
}
```

---

#### Forgot Password
```
POST /api/v1/auth/forgot-password
```
**Authentication:** None  
**Rate Limit:** 5/hour

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "If an account exists with this email, a password reset link has been sent."
  }
}
```
*Note: Always return success to prevent email enumeration*

---

#### Reset Password
```
POST /api/v1/auth/reset-password
```
**Authentication:** None

**Request Body:**
```json
{
  "token": "abc123...",
  "password": "NewSecurePass123!",
  "confirmPassword": "NewSecurePass123!"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Password reset successful. Please login with your new password."
  }
}
```

---

#### Verify Email
```
POST /api/v1/auth/verify-email
```
**Authentication:** None

**Request Body:**
```json
{
  "token": "verification-token..."
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Email verified successfully"
  }
}
```

---

#### Resend Verification Email
```
POST /api/v1/auth/resend-verification
```
**Authentication:** Required  
**Rate Limit:** 3/hour

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Verification email sent"
  }
}
```

---

#### Get Current User
```
GET /api/v1/auth/me
```
**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "user",
    "emailVerified": true,
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### User Management Endpoints

#### List Users (Admin)
```
GET /api/v1/users
```
**Authentication:** Required  
**Authorization:** Admin, Super Admin

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| page | integer | Page number |
| limit | integer | Items per page |
| sort | string | Sort field |
| status | string | Filter by status |
| role | string | Filter by role |
| q | string | Search query |

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "507f1f77bcf86cd799439011",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user",
      "status": "active",
      "createdAt": "2024-01-15T10:30:00.000Z"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

---

#### Get User by ID (Admin)
```
GET /api/v1/users/:id
```
**Authentication:** Required  
**Authorization:** Admin, Super Admin

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "user",
    "status": "active",
    "emailVerified": true,
    "lastLoginAt": "2024-01-15T10:30:00.000Z",
    "createdAt": "2024-01-10T08:00:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

#### Create User (Admin)
```
POST /api/v1/users
```
**Authentication:** Required  
**Authorization:** Admin, Super Admin

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "password": "TempPass123!",
  "firstName": "Jane",
  "lastName": "Smith",
  "role": "user",
  "sendWelcomeEmail": true,
  "requirePasswordChange": true
}
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439012",
    "email": "newuser@example.com",
    "firstName": "Jane",
    "lastName": "Smith",
    "role": "user",
    "status": "pending"
  }
}
```

---

#### Update User (Admin)
```
PUT /api/v1/users/:id
```
**Authentication:** Required  
**Authorization:** Admin, Super Admin

**Request Body:**
```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "role": "manager",
  "status": "active"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439012",
    "email": "newuser@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "role": "manager",
    "status": "active"
  }
}
```

---

#### Delete User (Admin)
```
DELETE /api/v1/users/:id
```
**Authentication:** Required  
**Authorization:** Super Admin

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| hard | boolean | false | Permanently delete (vs soft delete) |

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "User deleted successfully"
  }
}
```

---

#### Update User Profile (Self)
```
PUT /api/v1/users/profile
```
**Authentication:** Required

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "avatar": "https://..."
}
```

---

#### Change Password (Self)
```
PUT /api/v1/users/password
```
**Authentication:** Required

**Request Body:**
```json
{
  "currentPassword": "OldPass123!",
  "newPassword": "NewPass456!",
  "confirmPassword": "NewPass456!"
}
```

---

#### Update Preferences (Self)
```
PUT /api/v1/users/preferences
```
**Authentication:** Required

**Request Body:**
```json
{
  "theme": "dark",
  "language": "en",
  "timezone": "America/New_York",
  "emailNotifications": {
    "marketing": false,
    "productUpdates": true,
    "securityAlerts": true
  }
}
```

---

### Search Endpoint

#### Global Search
```
GET /api/v1/search
```
**Authentication:** Required

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| q | string | Yes | Search query |
| type | string | No | Resource type filter |
| limit | integer | No | Max results (default: 10) |

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "users": [
      { "id": "...", "email": "...", "name": "..." }
    ],
    "resources": [
      { "id": "...", "title": "...", "type": "..." }
    ]
  },
  "meta": {
    "query": "search term",
    "totalResults": 15
  }
}
```

---

### Audit Log Endpoints (Admin)

#### List Audit Logs
```
GET /api/v1/admin/audit-logs
```
**Authentication:** Required  
**Authorization:** Admin, Super Admin

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| userId | string | Filter by user |
| action | string | Filter by action type |
| resource | string | Filter by resource type |
| startDate | string | Start of date range |
| endDate | string | End of date range |

---

### System Settings Endpoints (Admin)

#### Get Settings
```
GET /api/v1/admin/settings
```
**Authentication:** Required  
**Authorization:** Super Admin

#### Update Settings
```
PUT /api/v1/admin/settings
```
**Authentication:** Required  
**Authorization:** Super Admin

---

## Webhook Endpoints (If Applicable)

### Stripe Webhook
```
POST /api/v1/webhooks/stripe
```
**Authentication:** Stripe signature verification  
**Content-Type:** `application/json`

**Headers:**
```
Stripe-Signature: t=1492774577,v1=5257a869...
```

---

## File Upload Endpoints

### Upload File
```
POST /api/v1/files/upload
```
**Authentication:** Required  
**Content-Type:** `multipart/form-data`  
**Rate Limit:** 20/hour

**Request:**
```
Content-Type: multipart/form-data
file: (binary)
folder: "avatars"
```

**Constraints:**
| Constraint | Value |
|------------|-------|
| Max File Size | 10 MB |
| Allowed Types | jpeg, png, gif, pdf, doc, docx |

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "file_abc123",
    "filename": "document.pdf",
    "url": "https://cdn.example.com/files/...",
    "size": 1024567,
    "mimeType": "application/pdf"
  }
}
```

---

## Custom Resource Endpoints Template

Use this template for application-specific resources:

### List [Resources]
```
GET /api/v1/[resources]
```
**Authentication:** [Required/None]  
**Authorization:** [Roles]

### Get [Resource]
```
GET /api/v1/[resources]/:id
```

### Create [Resource]
```
POST /api/v1/[resources]
```

### Update [Resource]
```
PUT /api/v1/[resources]/:id
```

### Delete [Resource]
```
DELETE /api/v1/[resources]/:id
```

---

## API Documentation Generation

### OpenAPI/Swagger
Generate OpenAPI 3.0 specification from these definitions and serve at:
- Swagger UI: `GET /api/docs`
- OpenAPI JSON: `GET /api/docs.json`

### Postman Collection
Export Postman collection for testing at:
- `GET /api/docs/postman`
