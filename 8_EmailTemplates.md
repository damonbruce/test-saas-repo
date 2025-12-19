# Email Templates

## Overview

This document defines all transactional and marketing email templates, their triggers, variables, and content guidelines.

---

## Email Configuration

### General Settings
| Setting | Value |
|---------|-------|
| From Email | `noreply@[domain].com` |
| From Name | [Application Name] |
| Reply-To Email | `support@[domain].com` |
| Unsubscribe URL | `https://[domain].com/unsubscribe` |
| Logo URL | `https://cdn.[domain].com/logo.png` |
| Primary Color | `#[hex-code]` |
| Footer Address | [Company Address] |

### Email Categories
| Category | Unsubscribe Option | Priority |
|----------|-------------------|----------|
| Transactional | No | High |
| Account | No | High |
| Billing | No | High |
| Marketing | Yes | Low |
| Digest | Yes | Low |

---

## Email Template Structure

### Base HTML Template
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{subject}}</title>
</head>
<body style="margin: 0; padding: 0; background-color: #f4f4f4; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;">
  <table width="100%" cellpadding="0" cellspacing="0" style="background-color: #f4f4f4;">
    <tr>
      <td align="center" style="padding: 40px 20px;">
        <table width="600" cellpadding="0" cellspacing="0" style="background-color: #ffffff; border-radius: 8px; overflow: hidden;">
          <!-- Header -->
          <tr>
            <td style="padding: 30px; text-align: center; background-color: {{primaryColor}};">
              <img src="{{logoUrl}}" alt="{{appName}}" height="40">
            </td>
          </tr>
          
          <!-- Content -->
          <tr>
            <td style="padding: 40px 30px;">
              {{content}}
            </td>
          </tr>
          
          <!-- Footer -->
          <tr>
            <td style="padding: 20px 30px; background-color: #f8f8f8; text-align: center; font-size: 12px; color: #666;">
              <p style="margin: 0 0 10px;">{{footerAddress}}</p>
              <p style="margin: 0;">
                {{#if showUnsubscribe}}
                <a href="{{unsubscribeUrl}}" style="color: #666;">Unsubscribe</a> |
                {{/if}}
                <a href="{{privacyUrl}}" style="color: #666;">Privacy Policy</a>
              </p>
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
</body>
</html>
```

---

## Transactional Emails

### 1. Welcome Email
**Trigger:** User completes registration  
**Category:** Transactional  
**Subject:** `Welcome to {{appName}}! 🎉`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{email}}` | User's email | john@example.com |
| `{{loginUrl}}` | Login page URL | https://app.domain.com/login |
| `{{gettingStartedUrl}}` | Onboarding guide | https://docs.domain.com/getting-started |

#### Content
```
Hi {{firstName}},

Welcome to {{appName}}! We're excited to have you on board.

Your account has been created successfully. Here's what you can do next:

1. **Complete your profile** - Add your details to personalize your experience
2. **Explore features** - Discover what {{appName}} can do for you
3. **Get help** - Check our docs or reach out to support

[Get Started Button → {{loginUrl}}]

If you have any questions, just reply to this email—we're here to help.

Best,
The {{appName}} Team
```

---

### 2. Email Verification
**Trigger:** User registers (if email verification required)  
**Category:** Transactional  
**Subject:** `Verify your email address`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{verificationUrl}}` | Verification link | https://app.domain.com/verify?token=xxx |
| `{{expiryHours}}` | Link expiry time | 24 |

#### Content
```
Hi {{firstName}},

Thanks for signing up! Please verify your email address to complete your registration.

[Verify Email Button → {{verificationUrl}}]

This link will expire in {{expiryHours}} hours.

If you didn't create an account with {{appName}}, you can safely ignore this email.

Best,
The {{appName}} Team
```

---

### 3. Password Reset Request
**Trigger:** User requests password reset  
**Category:** Transactional  
**Subject:** `Reset your password`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{resetUrl}}` | Password reset link | https://app.domain.com/reset?token=xxx |
| `{{expiryMinutes}}` | Link expiry time | 60 |
| `{{ipAddress}}` | Request IP | 192.168.1.1 |
| `{{requestTime}}` | Request timestamp | Jan 15, 2024 at 10:30 AM |

#### Content
```
Hi {{firstName}},

We received a request to reset your password. Click the button below to create a new password:

[Reset Password Button → {{resetUrl}}]

This link will expire in {{expiryMinutes}} minutes.

**Request details:**
- Time: {{requestTime}}
- IP Address: {{ipAddress}}

If you didn't request a password reset, please ignore this email or contact support if you're concerned about your account security.

Best,
The {{appName}} Team
```

---

### 4. Password Changed Confirmation
**Trigger:** User successfully changes password  
**Category:** Account Security  
**Subject:** `Your password has been changed`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{changedAt}}` | Change timestamp | Jan 15, 2024 at 10:30 AM |
| `{{ipAddress}}` | IP that made change | 192.168.1.1 |
| `{{supportUrl}}` | Support contact URL | https://domain.com/support |

#### Content
```
Hi {{firstName}},

Your password was successfully changed on {{changedAt}}.

**Change details:**
- Time: {{changedAt}}
- IP Address: {{ipAddress}}

If you made this change, you can disregard this email.

**If you didn't change your password:**
1. Reset your password immediately
2. Review your account activity
3. Contact our support team

[Contact Support Button → {{supportUrl}}]

Best,
The {{appName}} Security Team
```

---

### 5. New Login Alert
**Trigger:** Login from new device/location (if enabled)  
**Category:** Account Security  
**Subject:** `New sign-in to your account`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{deviceInfo}}` | Device description | Chrome on Windows |
| `{{location}}` | Approximate location | San Francisco, CA |
| `{{ipAddress}}` | Login IP | 192.168.1.1 |
| `{{loginTime}}` | Login timestamp | Jan 15, 2024 at 10:30 AM |
| `{{securityUrl}}` | Security settings URL | https://app.domain.com/settings/security |

#### Content
```
Hi {{firstName}},

We noticed a new sign-in to your {{appName}} account.

**Sign-in details:**
- Device: {{deviceInfo}}
- Location: {{location}}
- IP Address: {{ipAddress}}
- Time: {{loginTime}}

If this was you, you can ignore this message.

If you don't recognize this activity, please secure your account immediately:

[Secure My Account Button → {{securityUrl}}]

Best,
The {{appName}} Security Team
```

---

## Billing Emails

### 6. Subscription Confirmation
**Trigger:** Subscription created/upgraded  
**Category:** Billing  
**Subject:** `Your {{appName}} {{planName}} subscription is confirmed`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{planName}}` | Subscription plan | Pro |
| `{{amount}}` | Amount charged | $29.00 |
| `{{billingCycle}}` | Monthly/Annual | monthly |
| `{{startDate}}` | Subscription start | Jan 15, 2024 |
| `{{nextBillingDate}}` | Next billing | Feb 15, 2024 |
| `{{features}}` | Plan features array | [Feature list] |
| `{{billingUrl}}` | Billing settings | https://app.domain.com/billing |

#### Content
```
Hi {{firstName}},

Thank you for subscribing to {{appName}} {{planName}}! Your subscription is now active.

**Subscription details:**
- Plan: {{planName}}
- Amount: {{amount}}/{{billingCycle}}
- Start date: {{startDate}}
- Next billing: {{nextBillingDate}}

**What's included in your plan:**
{{#each features}}
✓ {{this}}
{{/each}}

You can manage your subscription anytime from your billing settings.

[Manage Subscription Button → {{billingUrl}}]

Thanks for choosing {{appName}}!

Best,
The {{appName}} Team
```

---

### 7. Invoice/Receipt
**Trigger:** Payment processed  
**Category:** Billing  
**Subject:** `Receipt for your {{appName}} payment - {{invoiceNumber}}`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{invoiceNumber}}` | Invoice number | INV-2024-0042 |
| `{{amount}}` | Amount paid | $29.00 |
| `{{paymentDate}}` | Payment date | Jan 15, 2024 |
| `{{paymentMethod}}` | Card type + last 4 | Visa •••• 4242 |
| `{{description}}` | Item description | Pro Plan - Monthly |
| `{{invoiceUrl}}` | PDF invoice URL | https://... |

#### Content
```
Hi {{firstName}},

Thank you for your payment! Here's your receipt.

**Receipt #{{invoiceNumber}}**

Amount paid: {{amount}}
Date: {{paymentDate}}
Payment method: {{paymentMethod}}

**Description:**
{{description}}

[Download Invoice (PDF) Button → {{invoiceUrl}}]

If you have any questions about this charge, please contact our support team.

Best,
The {{appName}} Team
```

---

### 8. Payment Failed
**Trigger:** Payment attempt failed  
**Category:** Billing (Urgent)  
**Subject:** `⚠️ Action required: Payment failed for {{appName}}`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{amount}}` | Failed amount | $29.00 |
| `{{failureReason}}` | Why it failed | Card declined |
| `{{retryDate}}` | Next retry date | Jan 18, 2024 |
| `{{updatePaymentUrl}}` | Update payment URL | https://app.domain.com/billing |
| `{{suspensionDate}}` | When access lost | Jan 22, 2024 |

#### Content
```
Hi {{firstName}},

We were unable to process your payment of {{amount}} for your {{appName}} subscription.

**Reason:** {{failureReason}}

To avoid any interruption to your service, please update your payment information.

[Update Payment Method Button → {{updatePaymentUrl}}]

We'll automatically retry on {{retryDate}}. If the payment continues to fail, your subscription will be suspended on {{suspensionDate}}.

Need help? Reply to this email or contact our support team.

Best,
The {{appName}} Team
```

---

### 9. Subscription Canceled
**Trigger:** Subscription cancelled  
**Category:** Billing  
**Subject:** `We're sorry to see you go`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{planName}}` | Plan being canceled | Pro |
| `{{endDate}}` | Access end date | Feb 15, 2024 |
| `{{feedbackUrl}}` | Feedback survey | https://... |
| `{{reactivateUrl}}` | Resubscribe URL | https://app.domain.com/pricing |

#### Content
```
Hi {{firstName}},

Your {{appName}} {{planName}} subscription has been canceled.

**What happens next:**
- You'll continue to have access until {{endDate}}
- After that, your account will revert to the Free plan
- Your data will be preserved

Changed your mind? You can reactivate anytime:

[Reactivate Subscription Button → {{reactivateUrl}}]

We'd love to hear your feedback to help us improve:

[Share Feedback Button → {{feedbackUrl}}]

Thank you for being part of {{appName}}.

Best,
The {{appName}} Team
```

---

## Marketing Emails (Optional)

### 10. Weekly Digest
**Trigger:** Scheduled (weekly)  
**Category:** Marketing (Unsubscribable)  
**Subject:** `Your weekly {{appName}} summary`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{weekStart}}` | Week start date | Jan 8, 2024 |
| `{{weekEnd}}` | Week end date | Jan 14, 2024 |
| `{{metrics}}` | Activity metrics | Object with stats |
| `{{highlights}}` | Key highlights | Array |
| `{{dashboardUrl}}` | Dashboard link | https://app.domain.com |

#### Content
```
Hi {{firstName}},

Here's your {{appName}} summary for {{weekStart}} - {{weekEnd}}.

**Your Activity:**
- [Metric 1]: {{metrics.metric1}}
- [Metric 2]: {{metrics.metric2}}
- [Metric 3]: {{metrics.metric3}}

**Highlights:**
{{#each highlights}}
• {{this}}
{{/each}}

[View Full Report Button → {{dashboardUrl}}]

Keep up the great work!

Best,
The {{appName}} Team

---
You're receiving this because you subscribed to weekly updates.
[Unsubscribe from digest emails]
```

---

### 11. Trial Ending Reminder
**Trigger:** X days before trial ends  
**Category:** Billing  
**Subject:** `Your trial ends in {{daysRemaining}} days`

#### Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `{{firstName}}` | User's first name | John |
| `{{daysRemaining}}` | Days until end | 3 |
| `{{trialEndDate}}` | Trial end date | Jan 18, 2024 |
| `{{upgradeUrl}}` | Pricing/upgrade URL | https://app.domain.com/pricing |
| `{{usageHighlights}}` | What they've done | Array |

#### Content
```
Hi {{firstName}},

Your {{appName}} trial ends in {{daysRemaining}} days ({{trialEndDate}}).

**What you've accomplished during your trial:**
{{#each usageHighlights}}
✓ {{this}}
{{/each}}

Don't lose access to these features! Upgrade now to continue:

[Upgrade Now Button → {{upgradeUrl}}]

Questions about which plan is right for you? Reply to this email—we're happy to help!

Best,
The {{appName}} Team
```

---

## Admin Notification Emails

### 12. New User Signup Alert (Admin)
**Trigger:** New user registration  
**Category:** Admin Notification  
**To:** Admin notification list  
**Subject:** `[{{appName}}] New user signup: {{userEmail}}`

#### Variables
| Variable | Description |
|----------|-------------|
| `{{userEmail}}` | New user's email |
| `{{userName}}` | New user's name |
| `{{signupTime}}` | Registration time |
| `{{signupSource}}` | How they signed up |
| `{{adminUrl}}` | Admin panel URL |

---

### 13. Critical Error Alert (Admin)
**Trigger:** Critical system error  
**Category:** Admin Notification  
**To:** Dev/ops notification list  
**Subject:** `🚨 [{{appName}}] Critical Error Alert`

#### Variables
| Variable | Description |
|----------|-------------|
| `{{errorMessage}}` | Error description |
| `{{errorStack}}` | Stack trace |
| `{{affectedEndpoint}}` | API endpoint |
| `{{errorCount}}` | Occurrences |
| `{{monitoringUrl}}` | Monitoring dashboard |

---

## Email Testing Checklist

### Before Launch
- [ ] Test all email templates with real data
- [ ] Verify all links work correctly
- [ ] Check rendering in multiple email clients:
  - [ ] Gmail (web)
  - [ ] Outlook (web & desktop)
  - [ ] Apple Mail
  - [ ] Mobile (iOS & Android)
- [ ] Validate variables are populated
- [ ] Test unsubscribe links
- [ ] Check spam score
- [ ] Verify from address authentication (SPF, DKIM, DMARC)

### Email Clients to Test
| Client | Priority |
|--------|----------|
| Gmail (web) | High |
| Outlook.com | High |
| Apple Mail | High |
| Outlook Desktop | Medium |
| Yahoo Mail | Medium |
| Gmail (mobile) | High |
| iOS Mail | High |
| Android Gmail | High |
