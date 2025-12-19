# Third-Party Integrations

## Overview

This document defines all third-party service integrations, their configurations, and implementation requirements.

---

## Payment Processing

### Primary Payment Provider
| Setting | Value |
|---------|-------|
| Provider | [Stripe / PayPal / Braintree / Square] |
| Enabled | [Yes/No] |
| Environment | [Test / Live] |

### Stripe Configuration (Recommended)
| Setting | Value |
|---------|-------|
| API Version | [2024-xx-xx] |
| Publishable Key | [pk_test_... or pk_live_...] |
| Secret Key | [Stored in environment] |
| Webhook Secret | [Stored in environment] |
| Webhook Endpoint | `/api/v1/webhooks/stripe` |

#### Stripe Products to Configure
| Product | Type | Price ID Pattern |
|---------|------|-----------------|
| Starter Plan (Monthly) | Recurring | `price_starter_monthly` |
| Starter Plan (Annual) | Recurring | `price_starter_annual` |
| Pro Plan (Monthly) | Recurring | `price_pro_monthly` |
| Pro Plan (Annual) | Recurring | `price_pro_annual` |
| Enterprise Plan | Custom | Contact sales |

#### Stripe Webhook Events to Handle
| Event | Action |
|-------|--------|
| `checkout.session.completed` | Create subscription, update user |
| `customer.subscription.created` | Store subscription details |
| `customer.subscription.updated` | Update plan/status |
| `customer.subscription.deleted` | Handle cancellation |
| `invoice.paid` | Record payment, send receipt |
| `invoice.payment_failed` | Notify user, update status |
| `customer.updated` | Sync customer data |

#### Stripe Customer Portal
| Setting | Value |
|---------|-------|
| Enable Customer Portal | [Yes/No] |
| Allow Plan Changes | [Yes/No] |
| Allow Cancellation | [Yes/No] |
| Proration Behavior | [create_prorations / none / always_invoice] |

### PayPal Configuration (Alternative)
| Setting | Value |
|---------|-------|
| Client ID | [Stored in environment] |
| Client Secret | [Stored in environment] |
| Environment | [Sandbox / Production] |
| Webhook ID | [From PayPal Dashboard] |

---

## Email Service

### Primary Email Provider
| Setting | Value |
|---------|-------|
| Provider | [SendGrid / Postmark / Mailgun / AWS SES / Resend] |
| Enabled | [Yes/No] |

### SendGrid Configuration
| Setting | Value |
|---------|-------|
| API Key | [Stored in environment] |
| From Email | `noreply@[domain].com` |
| From Name | [Application Name] |
| Reply-To Email | `support@[domain].com` |

#### SendGrid Templates
| Template | Template ID | Variables |
|----------|-------------|-----------|
| Welcome Email | `d-xxxxx` | `{{firstName}}`, `{{loginUrl}}` |
| Email Verification | `d-xxxxx` | `{{firstName}}`, `{{verificationUrl}}`, `{{expiryHours}}` |
| Password Reset | `d-xxxxx` | `{{firstName}}`, `{{resetUrl}}`, `{{expiryMinutes}}` |
| Password Changed | `d-xxxxx` | `{{firstName}}`, `{{changedAt}}` |
| Invoice Receipt | `d-xxxxx` | `{{firstName}}`, `{{invoiceNumber}}`, `{{amount}}`, `{{invoiceUrl}}` |
| Subscription Confirmation | `d-xxxxx` | `{{firstName}}`, `{{planName}}`, `{{nextBillingDate}}` |
| Subscription Canceled | `d-xxxxx` | `{{firstName}}`, `{{endDate}}` |
| Payment Failed | `d-xxxxx` | `{{firstName}}`, `{{updatePaymentUrl}}` |
| Weekly Digest | `d-xxxxx` | `{{firstName}}`, `{{summaryData}}` |

### Postmark Configuration
| Setting | Value |
|---------|-------|
| Server Token | [Stored in environment] |
| From Email | `noreply@[domain].com` |
| Message Stream | [outbound / broadcast] |

### Email Configuration Options
| Setting | Value |
|---------|-------|
| Sandbox Mode | [Yes/No - for development] |
| Track Opens | [Yes/No] |
| Track Clicks | [Yes/No] |
| Unsubscribe Link | [Required for marketing emails] |

---

## File Storage

### Primary Storage Provider
| Setting | Value |
|---------|-------|
| Provider | [AWS S3 / Cloudflare R2 / Google Cloud Storage / Azure Blob] |
| Enabled | [Yes/No] |

### AWS S3 Configuration
| Setting | Value |
|---------|-------|
| Region | [us-east-1, etc.] |
| Bucket Name | [bucket-name] |
| Access Key ID | [Stored in environment] |
| Secret Access Key | [Stored in environment] |
| CDN URL | [CloudFront distribution URL] |

#### S3 Bucket Structure
```
bucket-name/
├── avatars/
│   └── {userId}/
├── uploads/
│   └── {userId}/
│       └── {year}/{month}/
├── public/
│   ├── images/
│   └── documents/
└── temp/
```

#### S3 Upload Configuration
| Setting | Value |
|---------|-------|
| Max File Size | [10 MB] |
| Presigned URL Expiry | [15 minutes] |
| Allowed MIME Types | `image/jpeg`, `image/png`, `image/gif`, `application/pdf` |
| Public Read Access | [Specific folders only] |

### Cloudflare R2 Configuration
| Setting | Value |
|---------|-------|
| Account ID | [Stored in environment] |
| Access Key ID | [Stored in environment] |
| Secret Access Key | [Stored in environment] |
| Bucket Name | [bucket-name] |
| Public URL | [Custom domain or R2.dev URL] |

---

## Analytics & Tracking

### Product Analytics
| Setting | Value |
|---------|-------|
| Provider | [Mixpanel / Amplitude / PostHog / Heap] |
| Enabled | [Yes/No] |

#### Mixpanel Configuration
| Setting | Value |
|---------|-------|
| Project Token | [Stored in environment] |
| API Secret | [Stored in environment - for server-side] |
| EU Data Residency | [Yes/No] |

#### Events to Track
| Event | Properties | Trigger |
|-------|------------|---------|
| `user_signed_up` | `method`, `source` | Registration complete |
| `user_logged_in` | `method` | Login success |
| `subscription_started` | `plan`, `billing_cycle` | Subscription created |
| `subscription_upgraded` | `from_plan`, `to_plan` | Plan change |
| `subscription_canceled` | `plan`, `reason` | Cancellation |
| `feature_used` | `feature_name`, `count` | Feature interaction |
| `page_viewed` | `page_name`, `referrer` | Page load |
| `error_occurred` | `error_code`, `page` | Error displayed |

#### User Properties to Set
| Property | Value |
|----------|-------|
| `$email` | User email |
| `$name` | User full name |
| `plan` | Current subscription plan |
| `company` | Company name (if applicable) |
| `created_at` | Registration date |

### Web Analytics
| Setting | Value |
|---------|-------|
| Provider | [Google Analytics 4 / Plausible / Fathom] |
| Enabled | [Yes/No] |

#### Google Analytics 4 Configuration
| Setting | Value |
|---------|-------|
| Measurement ID | [G-XXXXXXXXXX] |
| Debug Mode | [Yes/No - development only] |
| Cookie Domain | [domain.com] |
| Anonymize IP | [Yes - recommended for GDPR] |

---

## Error Tracking & Monitoring

### Error Tracking
| Setting | Value |
|---------|-------|
| Provider | [Sentry / Bugsnag / Rollbar] |
| Enabled | [Yes/No] |

#### Sentry Configuration
| Setting | Value |
|---------|-------|
| DSN (Frontend) | [Stored in environment] |
| DSN (Backend) | [Stored in environment] |
| Environment | [development / staging / production] |
| Release Tracking | [Yes/No] |
| Sample Rate | [1.0 for all, 0.1 for 10%] |

#### Sentry Context to Include
```typescript
Sentry.setUser({
  id: user.id,
  email: user.email,
  subscription: user.plan
});

Sentry.setTags({
  environment: process.env.NODE_ENV,
  version: process.env.APP_VERSION
});
```

### Application Performance Monitoring (APM)
| Setting | Value |
|---------|-------|
| Provider | [Sentry Performance / New Relic / Datadog] |
| Enabled | [Yes/No] |
| Traces Sample Rate | [0.1 - 1.0] |

---

## SMS & Push Notifications

### SMS Provider (Optional)
| Setting | Value |
|---------|-------|
| Provider | [Twilio / Vonage / AWS SNS] |
| Enabled | [Yes/No] |

#### Twilio Configuration
| Setting | Value |
|---------|-------|
| Account SID | [Stored in environment] |
| Auth Token | [Stored in environment] |
| Phone Number | [+1XXXXXXXXXX] |
| Messaging Service SID | [Optional - for scaling] |

#### SMS Templates
| Template | Content |
|----------|---------|
| Verification Code | `Your [App] verification code is: {{code}}. Valid for {{minutes}} minutes.` |
| Password Reset | `Your [App] password reset code is: {{code}}. Valid for {{minutes}} minutes.` |
| Login Alert | `New login to your [App] account from {{location}}. If this wasn't you, secure your account immediately.` |

### Push Notifications (Optional)
| Setting | Value |
|---------|-------|
| Provider | [Firebase Cloud Messaging / OneSignal / Pusher] |
| Enabled | [Yes/No] |

---

## Search (Optional)

### Search Provider
| Setting | Value |
|---------|-------|
| Provider | [Algolia / Elasticsearch / Meilisearch / Typesense] |
| Enabled | [Yes/No] |

#### Algolia Configuration
| Setting | Value |
|---------|-------|
| Application ID | [Stored in environment] |
| Admin API Key | [Stored in environment - server only] |
| Search API Key | [Public - for frontend] |

#### Search Indexes
| Index Name | Model | Searchable Attributes | Filterable |
|------------|-------|----------------------|------------|
| `users` | User | `firstName`, `lastName`, `email` | `role`, `status` |
| `[resources]` | [Resource] | [fields] | [fields] |

---

## CDN & Asset Delivery

### CDN Provider
| Setting | Value |
|---------|-------|
| Provider | [CloudFront / Cloudflare / Fastly / Vercel Edge] |
| Enabled | [Yes/No] |

#### CDN Configuration
| Setting | Value |
|---------|-------|
| CDN URL | `https://cdn.[domain].com` |
| Cache TTL (Static) | [1 year] |
| Cache TTL (Dynamic) | [5 minutes - 1 hour] |
| Compression | [gzip, brotli] |

---

## Background Jobs (Optional)

### Job Queue Provider
| Setting | Value |
|---------|-------|
| Provider | [BullMQ / AWS SQS / RabbitMQ] |
| Enabled | [Yes/No] |

#### BullMQ Configuration
| Setting | Value |
|---------|-------|
| Redis URL | [Same as cache or separate] |
| Queue Prefix | `jobs:` |
| Default Attempts | 3 |
| Backoff Strategy | Exponential |

#### Scheduled Jobs
| Job Name | Schedule | Description |
|----------|----------|-------------|
| `cleanup-expired-tokens` | `0 * * * *` (hourly) | Remove expired tokens |
| `send-weekly-digest` | `0 9 * * 1` (Mon 9am) | Send weekly summary |
| `sync-subscriptions` | `0 0 * * *` (daily) | Sync with Stripe |
| `backup-database` | `0 2 * * *` (2am daily) | Trigger DB backup |
| `cleanup-temp-files` | `0 3 * * *` (3am daily) | Remove temp uploads |

---

## CRM & Support (Optional)

### Customer Support
| Setting | Value |
|---------|-------|
| Provider | [Intercom / Zendesk / Crisp / HelpScout] |
| Enabled | [Yes/No] |

#### Intercom Configuration
| Setting | Value |
|---------|-------|
| App ID | [From Intercom] |
| Identity Verification Secret | [Stored in environment] |

#### User Attributes to Sync
```typescript
{
  user_id: user.id,
  email: user.email,
  name: user.fullName,
  created_at: user.createdAt,
  plan: user.subscription?.plan,
  monthly_spend: user.subscription?.amount
}
```

---

## Feature Flags (Optional)

### Feature Flag Provider
| Setting | Value |
|---------|-------|
| Provider | [LaunchDarkly / Unleash / Flagsmith / Custom] |
| Enabled | [Yes/No] |

#### LaunchDarkly Configuration
| Setting | Value |
|---------|-------|
| SDK Key (Server) | [Stored in environment] |
| Client-side ID | [For frontend] |
| Streaming | [Yes/No] |

---

## Integration Environment Variables

```bash
# Payment - Stripe
STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Email - SendGrid
SENDGRID_API_KEY=SG.xxx
EMAIL_FROM=noreply@domain.com
EMAIL_FROM_NAME=Application Name

# Storage - AWS S3
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=AKIAXXXXXXXX
AWS_SECRET_ACCESS_KEY=xxxxxxxx
AWS_S3_BUCKET=bucket-name
CDN_URL=https://cdn.domain.com

# Analytics - Mixpanel
MIXPANEL_TOKEN=xxxxx
MIXPANEL_API_SECRET=xxxxx

# Error Tracking - Sentry
SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx
SENTRY_ENVIRONMENT=development

# SMS - Twilio (Optional)
TWILIO_ACCOUNT_SID=ACxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx

# Search - Algolia (Optional)
ALGOLIA_APP_ID=xxxxx
ALGOLIA_ADMIN_KEY=xxxxx
ALGOLIA_SEARCH_KEY=xxxxx

# Support - Intercom (Optional)
INTERCOM_APP_ID=xxxxx
INTERCOM_IDENTITY_SECRET=xxxxx

# Feature Flags (Optional)
LAUNCHDARKLY_SDK_KEY=sdk-xxx
```

---

## Integration Implementation Checklist

### Required Integrations
- [ ] Payment processing setup
- [ ] Email service configuration
- [ ] Error tracking setup
- [ ] Analytics implementation

### Recommended Integrations
- [ ] File storage
- [ ] CDN configuration
- [ ] Customer support widget
- [ ] Background job queue

### Optional Integrations
- [ ] SMS notifications
- [ ] Push notifications
- [ ] Search service
- [ ] Feature flags
