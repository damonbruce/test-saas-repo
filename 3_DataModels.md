# Data Models & Schema Definitions

## Overview

This document defines all data entities, their fields, relationships, and validation rules for the application. Each model should be implemented as a Mongoose schema (MongoDB) or equivalent for the chosen database.

---

## Base Model Fields

All models should include these standard fields unless explicitly excluded:

```typescript
interface BaseModel {
  _id: ObjectId;              // Primary key (auto-generated)
  createdAt: Date;            // Record creation timestamp
  updatedAt: Date;            // Last update timestamp
  createdBy?: ObjectId;       // User who created the record
  updatedBy?: ObjectId;       // User who last updated the record
}
```

### Soft Delete Configuration
| Setting | Value |
|---------|-------|
| Enable Soft Delete | [Yes/No] |
| Soft Delete Field | `deletedAt: Date \| null` |
| Include DeletedBy | [Yes/No] |

If soft delete is enabled, add to BaseModel:
```typescript
{
  deletedAt: Date | null;     // Soft delete timestamp
  deletedBy?: ObjectId;       // User who deleted the record
}
```

---

## User Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| email | String | Yes | Yes | - | User email address |
| passwordHash | String | Yes* | No | - | Hashed password (*not required for OAuth-only users) |
| firstName | String | Yes | No | - | User's first name |
| lastName | String | Yes | No | - | User's last name |
| displayName | String | No | No | - | Display/username |
| avatar | String | No | No | - | Avatar URL |
| phone | String | No | No | - | Phone number |
| role | String | Yes | No | 'user' | User role (enum) |
| status | String | Yes | No | 'pending' | Account status (enum) |
| emailVerified | Boolean | Yes | No | false | Email verification status |
| emailVerifiedAt | Date | No | No | - | When email was verified |
| lastLoginAt | Date | No | No | - | Last successful login |
| lastLoginIp | String | No | No | - | IP of last login |
| failedLoginAttempts | Number | Yes | No | 0 | Consecutive failed logins |
| lockedUntil | Date | No | No | - | Account lock expiry |
| passwordChangedAt | Date | No | No | - | Last password change |
| mustChangePassword | Boolean | Yes | No | false | Force password change |
| twoFactorEnabled | Boolean | Yes | No | false | 2FA status |
| twoFactorSecret | String | No | No | - | Encrypted 2FA secret |
| preferences | Object | No | No | {} | User preferences |
| metadata | Object | No | No | {} | Additional metadata |
| createdAt | Date | Yes | No | Now | Record creation |
| updatedAt | Date | Yes | No | Now | Last update |
| deletedAt | Date | No | No | null | Soft delete timestamp |

### Enums
```typescript
enum UserRole {
  SUPER_ADMIN = 'super_admin',
  ADMIN = 'admin',
  MANAGER = 'manager',
  USER = 'user',
  VIEWER = 'viewer'
}

enum UserStatus {
  PENDING = 'pending',       // Awaiting email verification
  ACTIVE = 'active',         // Normal active account
  SUSPENDED = 'suspended',   // Temporarily suspended
  DEACTIVATED = 'deactivated', // User-deactivated
  BANNED = 'banned'          // Permanently banned
}
```

### Indexes
```javascript
{ email: 1 }, { unique: true }
{ status: 1, role: 1 }
{ createdAt: -1 }
{ lastLoginAt: -1 }
```

### Validations
| Field | Validation Rules |
|-------|-----------------|
| email | Valid email format, max 255 chars, lowercase |
| firstName | Min 1, max 50 chars, letters/spaces/hyphens only |
| lastName | Min 1, max 50 chars, letters/spaces/hyphens only |
| phone | Valid phone format (E.164 recommended) |
| passwordHash | Min 60 chars (bcrypt output) |

### Preferences Schema
```typescript
interface UserPreferences {
  theme: 'light' | 'dark' | 'system';
  language: string;            // ISO 639-1 code
  timezone: string;            // IANA timezone
  dateFormat: string;          // e.g., 'MM/DD/YYYY'
  emailNotifications: {
    marketing: boolean;
    productUpdates: boolean;
    securityAlerts: boolean;
    weeklyDigest: boolean;
  };
  pushNotifications: boolean;
}
```

---

## Session Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | Yes | No | - | Reference to User |
| token | String | Yes | Yes | - | Session token (hashed) |
| refreshToken | String | No | Yes | - | Refresh token (hashed) |
| userAgent | String | No | No | - | Browser/client info |
| ipAddress | String | No | No | - | Client IP address |
| isValid | Boolean | Yes | No | true | Session validity |
| expiresAt | Date | Yes | No | - | Session expiration |
| lastActivityAt | Date | Yes | No | Now | Last activity timestamp |
| createdAt | Date | Yes | No | Now | Session creation |

### Indexes
```javascript
{ userId: 1, isValid: 1 }
{ token: 1 }, { unique: true }
{ expiresAt: 1 }, { expireAfterSeconds: 0 }  // TTL index
{ lastActivityAt: -1 }
```

---

## Audit Log Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | No | No | - | User who performed action |
| userEmail | String | No | No | - | Email snapshot (for deleted users) |
| action | String | Yes | No | - | Action type (enum) |
| resource | String | Yes | No | - | Resource type affected |
| resourceId | ObjectId | No | No | - | ID of affected resource |
| description | String | No | No | - | Human-readable description |
| changes | Object | No | No | - | Before/after values |
| ipAddress | String | No | No | - | Client IP |
| userAgent | String | No | No | - | Client info |
| requestId | String | No | No | - | Correlation ID |
| status | String | Yes | No | 'success' | Action outcome |
| errorMessage | String | No | No | - | Error details if failed |
| metadata | Object | No | No | {} | Additional context |
| createdAt | Date | Yes | No | Now | When action occurred |

### Action Types Enum
```typescript
enum AuditAction {
  // Authentication
  LOGIN = 'auth.login',
  LOGOUT = 'auth.logout',
  LOGIN_FAILED = 'auth.login_failed',
  PASSWORD_RESET_REQUEST = 'auth.password_reset_request',
  PASSWORD_RESET = 'auth.password_reset',
  PASSWORD_CHANGE = 'auth.password_change',
  TWO_FACTOR_ENABLE = 'auth.2fa_enable',
  TWO_FACTOR_DISABLE = 'auth.2fa_disable',
  
  // User Management
  USER_CREATE = 'user.create',
  USER_UPDATE = 'user.update',
  USER_DELETE = 'user.delete',
  USER_SUSPEND = 'user.suspend',
  USER_ACTIVATE = 'user.activate',
  USER_ROLE_CHANGE = 'user.role_change',
  
  // Resource Operations
  RESOURCE_CREATE = 'resource.create',
  RESOURCE_READ = 'resource.read',
  RESOURCE_UPDATE = 'resource.update',
  RESOURCE_DELETE = 'resource.delete',
  
  // Admin Actions
  SETTINGS_UPDATE = 'admin.settings_update',
  BULK_OPERATION = 'admin.bulk_operation',
  DATA_EXPORT = 'admin.data_export',
  
  // System Events
  SYSTEM_ERROR = 'system.error',
  CRON_JOB = 'system.cron_job'
}
```

### Changes Schema
```typescript
interface AuditChanges {
  before: Record<string, any>;  // Previous values
  after: Record<string, any>;   // New values
  fields: string[];             // List of changed fields
}
```

### Indexes
```javascript
{ userId: 1, createdAt: -1 }
{ action: 1, createdAt: -1 }
{ resource: 1, resourceId: 1, createdAt: -1 }
{ createdAt: 1 }, { expireAfterSeconds: 7776000 }  // 90 days TTL
```

---

## Password Reset Token Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | Yes | No | - | Reference to User |
| token | String | Yes | Yes | - | Reset token (hashed) |
| expiresAt | Date | Yes | No | - | Token expiration |
| usedAt | Date | No | No | - | When token was used |
| createdAt | Date | Yes | No | Now | Token creation |

### Indexes
```javascript
{ token: 1 }, { unique: true }
{ userId: 1, createdAt: -1 }
{ expiresAt: 1 }, { expireAfterSeconds: 0 }  // TTL index
```

---

## Email Verification Token Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | Yes | No | - | Reference to User |
| email | String | Yes | No | - | Email to verify |
| token | String | Yes | Yes | - | Verification token (hashed) |
| expiresAt | Date | Yes | No | - | Token expiration |
| verifiedAt | Date | No | No | - | When verified |
| createdAt | Date | Yes | No | Now | Token creation |

### Indexes
```javascript
{ token: 1 }, { unique: true }
{ userId: 1, createdAt: -1 }
{ expiresAt: 1 }, { expireAfterSeconds: 0 }
```

---

## Subscription Model (If Pricing Enabled)

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | Yes | No | - | Reference to User |
| stripeCustomerId | String | Yes | Yes | - | Stripe customer ID |
| stripeSubscriptionId | String | No | Yes | - | Stripe subscription ID |
| plan | String | Yes | No | 'free' | Current plan (enum) |
| status | String | Yes | No | 'active' | Subscription status |
| currentPeriodStart | Date | No | No | - | Billing period start |
| currentPeriodEnd | Date | No | No | - | Billing period end |
| cancelAtPeriodEnd | Boolean | Yes | No | false | Pending cancellation |
| canceledAt | Date | No | No | - | When canceled |
| trialStart | Date | No | No | - | Trial start date |
| trialEnd | Date | No | No | - | Trial end date |
| metadata | Object | No | No | {} | Additional data |
| createdAt | Date | Yes | No | Now | Record creation |
| updatedAt | Date | Yes | No | Now | Last update |

### Subscription Status Enum
```typescript
enum SubscriptionStatus {
  ACTIVE = 'active',
  TRIALING = 'trialing',
  PAST_DUE = 'past_due',
  CANCELED = 'canceled',
  UNPAID = 'unpaid',
  INCOMPLETE = 'incomplete'
}
```

### Plan Enum
```typescript
enum SubscriptionPlan {
  FREE = 'free',
  STARTER = 'starter',
  PROFESSIONAL = 'professional',
  ENTERPRISE = 'enterprise'
}
```

### Indexes
```javascript
{ userId: 1 }, { unique: true }
{ stripeCustomerId: 1 }, { unique: true }
{ stripeSubscriptionId: 1 }, { unique: true, sparse: true }
{ status: 1, currentPeriodEnd: 1 }
```

---

## Invoice Model (If Pricing Enabled)

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| userId | ObjectId | Yes | No | - | Reference to User |
| stripeInvoiceId | String | Yes | Yes | - | Stripe invoice ID |
| subscriptionId | ObjectId | No | No | - | Reference to Subscription |
| amount | Number | Yes | No | - | Amount in cents |
| currency | String | Yes | No | 'usd' | Currency code |
| status | String | Yes | No | - | Invoice status |
| invoiceNumber | String | No | No | - | Human-readable number |
| invoicePdf | String | No | No | - | PDF download URL |
| hostedInvoiceUrl | String | No | No | - | Stripe hosted URL |
| periodStart | Date | No | No | - | Service period start |
| periodEnd | Date | No | No | - | Service period end |
| paidAt | Date | No | No | - | Payment timestamp |
| createdAt | Date | Yes | No | Now | Record creation |

### Indexes
```javascript
{ userId: 1, createdAt: -1 }
{ stripeInvoiceId: 1 }, { unique: true }
{ status: 1, createdAt: -1 }
```

---

## Custom Entity Template

Use this template to define additional entities specific to your application:

### [Entity Name] Model

### Schema Definition
| Field | Type | Required | Unique | Default | Description |
|-------|------|----------|--------|---------|-------------|
| _id | ObjectId | Yes | Yes | Auto | Primary key |
| [field1] | [Type] | [Yes/No] | [Yes/No] | [Default] | [Description] |
| [field2] | [Type] | [Yes/No] | [Yes/No] | [Default] | [Description] |
| createdAt | Date | Yes | No | Now | Record creation |
| updatedAt | Date | Yes | No | Now | Last update |
| deletedAt | Date | No | No | null | Soft delete |

### Relationships
| Relationship | Type | Related Model | Field |
|--------------|------|---------------|-------|
| [Relationship] | [hasOne/hasMany/belongsTo] | [Model] | [fieldId] |

### Indexes
```javascript
{ [field]: 1 }, { unique: true }
{ createdAt: -1 }
```

### Validations
| Field | Validation Rules |
|-------|-----------------|
| [field] | [Rules] |

---

## Application-Specific Models

<!-- Define your custom models below using the template above -->

### [Model 1 Name]
[Use template above]

### [Model 2 Name]
[Use template above]

---

## Relationships Diagram

```
┌──────────────┐       ┌──────────────┐
│    User      │───────│   Session    │
│              │ 1   n │              │
└──────────────┘       └──────────────┘
       │
       │ 1
       │
       │ n
┌──────────────┐       ┌──────────────┐
│  AuditLog    │       │ Subscription │
│              │       │              │
└──────────────┘       └──────────────┘
                              │
                              │ 1
                              │
                              │ n
                       ┌──────────────┐
                       │   Invoice    │
                       │              │
                       └──────────────┘
```

---

## Data Validation Rules

### Common Validators
```typescript
const validators = {
  email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
  phone: /^\+?[1-9]\d{1,14}$/,  // E.164 format
  slug: /^[a-z0-9]+(?:-[a-z0-9]+)*$/,
  uuid: /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i,
  url: /^https?:\/\/[^\s/$.?#].[^\s]*$/,
  strongPassword: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/
};
```

### Field Length Limits
| Field Type | Min | Max |
|------------|-----|-----|
| Email | 5 | 255 |
| Password | 8 | 128 |
| Name | 1 | 100 |
| Title | 1 | 200 |
| Description | 0 | 5000 |
| Short Text | 0 | 500 |
| Long Text | 0 | 50000 |
| URL | 0 | 2048 |
| Phone | 7 | 20 |

---

## Seed Data Requirements

### Required Seed Data
1. **Super Admin User** - As defined in 1_ApplicationOverview.md
2. **Default Roles** - All roles from UserRole enum
3. **System Settings** - Default application settings

### Development Seed Data
1. **Test Users** - One user per role for testing
2. **Sample Data** - Representative data for each model

### Seed Data Script Location
`/Backend/src/seeds/`
