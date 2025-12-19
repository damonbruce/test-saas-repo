# Authentication & Authorization Configuration

## Overview

This document defines all authentication methods, authorization rules, security policies, and access control configurations for the application.

---

## Authentication Methods

### Primary Authentication
| Method | Enabled | Priority |
|--------|---------|----------|
| Email/Password | [Yes/No] | Primary |
| Magic Link (Passwordless) | [Yes/No] | - |
| OAuth 2.0 | [Yes/No] | - |
| SSO/SAML | [Yes/No] | Enterprise |

### OAuth Providers Configuration

#### Google OAuth
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Client ID | [From Google Cloud Console] |
| Client Secret | [Stored in environment variable] |
| Scopes | `openid`, `email`, `profile` |
| Callback URL | `/api/v1/auth/oauth/google/callback` |
| Auto-create Account | [Yes/No] |
| Allowed Domains | [Empty for all, or specific domains] |

#### GitHub OAuth
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Client ID | [From GitHub Developer Settings] |
| Client Secret | [Stored in environment variable] |
| Scopes | `user:email`, `read:user` |
| Callback URL | `/api/v1/auth/oauth/github/callback` |
| Auto-create Account | [Yes/No] |

#### Microsoft OAuth (Azure AD)
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Tenant ID | [Azure AD Tenant ID] |
| Client ID | [From Azure Portal] |
| Client Secret | [Stored in environment variable] |
| Scopes | `openid`, `email`, `profile`, `User.Read` |
| Callback URL | `/api/v1/auth/oauth/microsoft/callback` |
| Auto-create Account | [Yes/No] |

#### Apple Sign In
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Service ID | [From Apple Developer Portal] |
| Team ID | [Apple Team ID] |
| Key ID | [Private Key ID] |
| Private Key | [Stored in environment variable] |
| Callback URL | `/api/v1/auth/oauth/apple/callback` |

#### Custom OAuth Provider
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Provider Name | [Name] |
| Authorization URL | [URL] |
| Token URL | [URL] |
| User Info URL | [URL] |
| Client ID | [Stored in environment variable] |
| Client Secret | [Stored in environment variable] |
| Scopes | [Required scopes] |

---

## Password Security Policy

### Password Requirements
| Requirement | Value | Rationale |
|-------------|-------|-----------|
| Minimum Length | [8-16] | NIST recommends minimum 8 |
| Maximum Length | [64-128] | Allow passphrases |
| Require Uppercase | [Yes/No] | At least one A-Z |
| Require Lowercase | [Yes/No] | At least one a-z |
| Require Numbers | [Yes/No] | At least one 0-9 |
| Require Special Characters | [Yes/No] | At least one !@#$%^&*()... |
| Disallow Common Passwords | [Yes/No] | Check against breach lists |
| Disallow User Info | [Yes/No] | No email, name in password |
| Previous Passwords Blocked | [0-24] | Cannot reuse last N passwords |

### Password Expiration
| Setting | Value |
|---------|-------|
| Password Expiry Enabled | [Yes/No] |
| Expiry Period (days) | [0 for never, 30-365] |
| Warning Before Expiry (days) | [7-14] |
| Grace Period After Expiry (days) | [0-7] |

### Password Hashing
| Setting | Value |
|---------|-------|
| Algorithm | bcrypt |
| Salt Rounds | [10-12] |
| Pepper | [Yes/No - stored in environment] |

### Password Validation Regex
```javascript
// Example: Min 8 chars, 1 uppercase, 1 lowercase, 1 number, 1 special
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
```

---

## Multi-Factor Authentication (MFA/2FA)

### MFA Configuration
| Setting | Value |
|---------|-------|
| MFA Enabled | [Yes/No] |
| MFA Required for All | [Yes/No] |
| MFA Required for Roles | [admin, super_admin] |
| MFA Optional for Users | [Yes/No] |

### Supported MFA Methods
| Method | Enabled | Priority |
|--------|---------|----------|
| TOTP (Authenticator App) | [Yes/No] | Primary |
| SMS OTP | [Yes/No] | Backup |
| Email OTP | [Yes/No] | Backup |
| Hardware Key (WebAuthn) | [Yes/No] | Optional |
| Backup Codes | [Yes/No] | Recovery |

### TOTP Configuration
| Setting | Value |
|---------|-------|
| Issuer Name | [Application Name] |
| Algorithm | SHA1 |
| Digits | 6 |
| Period (seconds) | 30 |
| Window | 1 (allows ±1 period) |

### Backup Codes Configuration
| Setting | Value |
|---------|-------|
| Number of Codes | [8-12] |
| Code Length | [8-12] |
| Single Use | Yes |
| Regeneration Allowed | Yes |

---

## Session Management

### Session Configuration
| Setting | Value |
|---------|-------|
| Session Type | [JWT / Server-side Session] |
| Access Token Lifetime | [15 minutes - 1 hour] |
| Refresh Token Lifetime | [7-30 days] |
| Idle Timeout | [15-60 minutes] |
| Absolute Timeout | [8-24 hours] |
| Sliding Expiration | [Yes/No] |

### Remember Me
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Extended Duration | [7-30 days] |
| Extended Refresh Token | [30-90 days] |

### Concurrent Sessions
| Setting | Value |
|---------|-------|
| Allow Multiple Sessions | [Yes/No] |
| Maximum Sessions | [1-10 or unlimited] |
| Session Conflict Resolution | [Terminate oldest / Block new / Allow all] |

### Session Storage
| Setting | Value |
|---------|-------|
| Storage Type | [Redis / Database / In-memory] |
| Storage Prefix | `session:` |
| Encryption | [Yes/No] |

---

## Account Security

### Account Lockout Policy
| Setting | Value |
|---------|-------|
| Lockout Enabled | [Yes/No] |
| Max Failed Attempts | [3-10] |
| Lockout Duration (minutes) | [15-60] |
| Lockout Reset After (minutes) | [15-30] |
| Progressive Lockout | [Yes/No] |
| Admin Notification on Lockout | [Yes/No] |

### Progressive Lockout Schedule (if enabled)
| Failed Attempts | Lockout Duration |
|----------------|------------------|
| 3-5 | 15 minutes |
| 6-8 | 30 minutes |
| 9-10 | 1 hour |
| 11+ | 24 hours (admin unlock required) |

### Suspicious Activity Detection
| Activity | Action |
|----------|--------|
| Login from new device | [Notify / Require MFA / Block] |
| Login from new location | [Notify / Require MFA / Block] |
| Login from new IP | [Notify / Require MFA / Block] |
| Multiple failed logins | [Lock account / Notify admin] |
| Password changed | [Notify user] |
| Email changed | [Verify new email / Notify old email] |

---

## Authorization & Access Control

### RBAC (Role-Based Access Control)

#### Role Hierarchy
```
Super Admin
    └── Admin
        └── Manager
            └── User
                └── Viewer
```

#### Role Definitions

##### Super Admin
| Permission | Access |
|------------|--------|
| Users | Full CRUD + Delete |
| All Resources | Full Access |
| System Settings | Full Access |
| Audit Logs | Full Access |
| Role Management | Full Access |
| Billing | Full Access |

##### Admin
| Permission | Access |
|------------|--------|
| Users | CRUD (except Super Admins) |
| All Resources | Full Access |
| System Settings | View Only |
| Audit Logs | View Own + Team |
| Role Management | Assign up to Manager |
| Billing | View Only |

##### Manager
| Permission | Access |
|------------|--------|
| Users | View Team Only |
| Resources | Full Access (Team) |
| System Settings | No Access |
| Audit Logs | View Own |
| Role Management | No Access |
| Billing | No Access |

##### User
| Permission | Access |
|------------|--------|
| Users | View/Edit Self Only |
| Resources | CRUD Own Only |
| System Settings | No Access |
| Audit Logs | No Access |
| Role Management | No Access |
| Billing | View Own |

##### Viewer
| Permission | Access |
|------------|--------|
| Users | View Self Only |
| Resources | Read Only |
| System Settings | No Access |
| Audit Logs | No Access |
| Role Management | No Access |
| Billing | No Access |

### Permission Definitions
```typescript
enum Permission {
  // User permissions
  USER_CREATE = 'user:create',
  USER_READ = 'user:read',
  USER_UPDATE = 'user:update',
  USER_DELETE = 'user:delete',
  USER_MANAGE_ROLES = 'user:manage_roles',
  
  // Resource permissions
  RESOURCE_CREATE = 'resource:create',
  RESOURCE_READ = 'resource:read',
  RESOURCE_UPDATE = 'resource:update',
  RESOURCE_DELETE = 'resource:delete',
  
  // Admin permissions
  ADMIN_ACCESS = 'admin:access',
  ADMIN_SETTINGS = 'admin:settings',
  ADMIN_AUDIT_LOGS = 'admin:audit_logs',
  ADMIN_BILLING = 'admin:billing',
  
  // System permissions
  SYSTEM_SUPER_ADMIN = 'system:super_admin'
}
```

### Resource-Level Permissions (if applicable)
| Resource | Owner | Team | Public |
|----------|-------|------|--------|
| [Resource 1] | Full | [Read/Write/None] | [Read/None] |
| [Resource 2] | Full | [Read/Write/None] | [Read/None] |

---

## Token Configuration

### JWT Configuration
```typescript
interface JWTConfig {
  algorithm: 'HS256' | 'RS256';
  issuer: string;              // Application name/domain
  audience: string;            // API URL
  accessTokenSecret: string;   // From environment
  refreshTokenSecret: string;  // From environment
  accessTokenExpiry: string;   // e.g., '15m'
  refreshTokenExpiry: string;  // e.g., '7d'
}
```

### Token Blacklisting
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Storage | [Redis / Database] |
| TTL | [Match token expiry] |

### Refresh Token Rotation
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Reuse Detection | [Yes/No] |
| Reuse Action | [Revoke all tokens] |

---

## API Security

### API Key Authentication (if applicable)
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Key Length | [32-64 characters] |
| Key Prefix | [e.g., 'sk_live_', 'sk_test_'] |
| Hash Algorithm | SHA256 |
| Rate Limit per Key | [X requests/minute] |

### CORS Configuration
| Setting | Value |
|---------|-------|
| Enabled | Yes |
| Allowed Origins | [List or * for development] |
| Allowed Methods | GET, POST, PUT, PATCH, DELETE, OPTIONS |
| Allowed Headers | Content-Type, Authorization, X-Request-ID |
| Exposed Headers | X-RateLimit-Limit, X-RateLimit-Remaining |
| Credentials | true |
| Max Age | 86400 |

### Security Headers
```typescript
const securityHeaders = {
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
  'Content-Security-Policy': "default-src 'self'",
  'Referrer-Policy': 'strict-origin-when-cross-origin',
  'Permissions-Policy': 'camera=(), microphone=(), geolocation=()'
};
```

---

## Email Verification

### Configuration
| Setting | Value |
|---------|-------|
| Required | [Yes/No] |
| Token Expiry | [1-48 hours] |
| Resend Cooldown | [1-5 minutes] |
| Max Resends per Day | [3-10] |

### Verification Flow
1. User registers or changes email
2. Generate unique token (URL-safe, 32+ chars)
3. Send verification email with link
4. User clicks link within expiry period
5. Validate token and mark email verified
6. Invalidate token after use

---

## Password Reset

### Configuration
| Setting | Value |
|---------|-------|
| Token Expiry | [15 minutes - 1 hour] |
| Max Requests per Hour | [3-5] |
| Single Use Token | Yes |
| Invalidate on Password Change | Yes |

### Security Measures
- Always return success message (prevent email enumeration)
- Rate limit by IP and email
- Log all password reset requests
- Notify user of password change
- Invalidate all sessions on password reset (optional)

---

## IP-Based Security

### IP Restrictions (Optional)
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Mode | [Allowlist / Blocklist] |
| Admin IP Restriction | [Yes/No] |

### Allowlist IPs (if applicable)
```
# Office IPs
192.168.1.0/24
10.0.0.0/8

# VPN IPs
203.0.113.0/24
```

### Geographic Restrictions (Optional)
| Setting | Value |
|---------|-------|
| Enabled | [Yes/No] |
| Mode | [Allow / Block] |
| Countries | [ISO country codes] |

---

## Audit & Compliance

### Authentication Events to Log
| Event | Log Level | Details to Capture |
|-------|-----------|-------------------|
| Login Success | INFO | User ID, IP, User Agent, Method |
| Login Failure | WARN | Email (hashed), IP, Reason |
| Logout | INFO | User ID, Session ID |
| Password Change | INFO | User ID, IP |
| Password Reset Request | INFO | Email (hashed), IP |
| Password Reset Complete | INFO | User ID, IP |
| MFA Enabled | INFO | User ID, Method |
| MFA Disabled | WARN | User ID, IP |
| Account Locked | WARN | User ID, IP, Reason |
| Account Unlocked | INFO | User ID, Admin ID |
| Session Revoked | INFO | User ID, Session ID, Reason |

### Compliance Features
| Feature | Enabled | Notes |
|---------|---------|-------|
| Data Encryption at Rest | [Yes/No] | |
| Data Encryption in Transit | Yes | TLS 1.2+ required |
| Audit Trail | [Yes/No] | [Retention period] |
| User Consent Tracking | [Yes/No] | |
| Right to Be Forgotten | [Yes/No] | GDPR requirement |
| Data Export | [Yes/No] | GDPR requirement |

---

## Environment Variables

### Required Auth Environment Variables
```bash
# JWT
JWT_ACCESS_SECRET=<strong-random-string-min-32-chars>
JWT_REFRESH_SECRET=<different-strong-random-string>
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# OAuth - Google
GOOGLE_CLIENT_ID=<from-google-console>
GOOGLE_CLIENT_SECRET=<from-google-console>

# OAuth - GitHub
GITHUB_CLIENT_ID=<from-github>
GITHUB_CLIENT_SECRET=<from-github>

# OAuth - Microsoft
MICROSOFT_TENANT_ID=<azure-tenant-id>
MICROSOFT_CLIENT_ID=<from-azure>
MICROSOFT_CLIENT_SECRET=<from-azure>

# MFA
MFA_ISSUER=<application-name>
MFA_ENCRYPTION_KEY=<32-byte-encryption-key>

# Session
SESSION_SECRET=<strong-random-string>
SESSION_STORE_URL=redis://localhost:6379

# Security
BCRYPT_SALT_ROUNDS=12
PASSWORD_PEPPER=<optional-pepper-string>
```

---

## Implementation Checklist

### Authentication
- [ ] Email/password authentication
- [ ] Password hashing with bcrypt
- [ ] JWT token generation and validation
- [ ] Refresh token rotation
- [ ] OAuth provider integration
- [ ] Email verification flow
- [ ] Password reset flow
- [ ] Session management

### Security
- [ ] Account lockout after failed attempts
- [ ] Rate limiting on auth endpoints
- [ ] CORS configuration
- [ ] Security headers
- [ ] MFA implementation (if enabled)
- [ ] Token blacklisting (if enabled)

### Authorization
- [ ] Role-based access control
- [ ] Permission checking middleware
- [ ] Resource-level authorization
- [ ] Admin authorization

### Compliance
- [ ] Audit logging
- [ ] Secure password storage
- [ ] Session security
- [ ] Data encryption
