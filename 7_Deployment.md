# Deployment & Infrastructure

## Overview

This document defines the deployment strategy, infrastructure configuration, CI/CD pipelines, and operational requirements for the application.

---

## Environment Configuration

### Environments
| Environment | Purpose | URL | Branch |
|-------------|---------|-----|--------|
| Development | Local development | `http://localhost:3000` | feature/* |
| Staging | Pre-production testing | `https://staging.[domain].com` | develop |
| Production | Live application | `https://[domain].com` | main |

### Environment Parity
All environments should be as similar as possible, differing only in:
- Scale (replicas, instance sizes)
- Data (real vs. synthetic)
- Third-party services (test vs. live keys)
- Debug settings

---

## Hosting Platform

### Primary Hosting
| Setting | Value |
|---------|-------|
| Platform | [Vercel / AWS / GCP / Azure / DigitalOcean / Railway] |
| Region | [us-east-1, etc.] |
| Multi-region | [Yes/No] |

### Component Hosting

#### Frontend Hosting
| Setting | Value |
|---------|-------|
| Platform | [Vercel / Cloudflare Pages / AWS Amplify / Netlify] |
| Build Command | `npm run build` |
| Output Directory | `dist` or `build` |
| Node Version | 20.x |

#### Backend Hosting
| Setting | Value |
|---------|-------|
| Platform | [AWS ECS / GCP Cloud Run / Railway / Render / DigitalOcean App Platform] |
| Container Registry | [ECR / GCR / Docker Hub] |
| Instance Type | [Varies by platform] |
| Auto-scaling | [Yes/No] |
| Min Instances | [1-2] |
| Max Instances | [5-20] |

#### Database Hosting
| Setting | Value |
|---------|-------|
| Platform | [MongoDB Atlas / AWS DocumentDB / Self-hosted] |
| Cluster Type | [Shared / Dedicated] |
| Region | [Same as backend] |
| Backup Enabled | Yes |
| Backup Retention | [7-30 days] |

#### Cache Hosting (Redis)
| Setting | Value |
|---------|-------|
| Platform | [Upstash / Redis Cloud / AWS ElastiCache / Self-hosted] |
| Cluster Mode | [Yes/No] |
| Memory | [256MB - 4GB] |
| Eviction Policy | [allkeys-lru] |

---

## Domain & SSL Configuration

### Domain Setup
| Setting | Value |
|---------|-------|
| Root Domain | [domain.com] |
| WWW Redirect | [Yes - redirect to root] |
| API Subdomain | `api.[domain].com` |
| Staging Subdomain | `staging.[domain].com` |
| CDN Subdomain | `cdn.[domain].com` |

### DNS Configuration
```
# A Records (or CNAME for some platforms)
@           A       [IP or platform value]
www         CNAME   [domain.com or platform value]
api         CNAME   [api-service.platform.com]
staging     CNAME   [staging-service.platform.com]

# MX Records (for email)
@           MX      [mail provider records]

# TXT Records
@           TXT     "v=spf1 include:[email-provider] ~all"
_dmarc      TXT     "v=DMARC1; p=quarantine; rua=mailto:dmarc@[domain].com"

# Verification Records
_vercel     TXT     [platform verification]
```

### SSL/TLS Configuration
| Setting | Value |
|---------|-------|
| SSL Provider | [Let's Encrypt / Platform managed / Custom] |
| Minimum TLS Version | 1.2 |
| HSTS Enabled | Yes |
| HSTS Max Age | 31536000 (1 year) |
| HSTS Include Subdomains | Yes |
| HSTS Preload | [Yes/No] |

---

## CI/CD Pipeline

### Pipeline Stages
```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Lint   │───▶│  Test   │───▶│  Build  │───▶│ Deploy  │───▶│ Verify  │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

### CI/CD Platform
| Setting | Value |
|---------|-------|
| Platform | [GitHub Actions / GitLab CI / CircleCI / Jenkins] |
| Artifact Storage | [Platform default / S3] |
| Secret Management | [Platform secrets / Vault] |

### GitHub Actions Workflow

#### Pull Request Workflow
```yaml
# .github/workflows/pr.yml
name: PR Checks

on:
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  test:
    runs-on: ubuntu-latest
    services:
      mongodb:
        image: mongo:7
        ports:
          - 27017:27017
      redis:
        image: redis:7
        ports:
          - 6379:6379
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v3

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
```

#### Deployment Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, develop]

jobs:
  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Staging
        run: |
          # Platform-specific deployment

  deploy-production:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Production
        run: |
          # Platform-specific deployment
      - name: Notify on Success
        run: |
          # Send notification
```

### Deployment Strategy
| Setting | Value |
|---------|-------|
| Strategy | [Rolling / Blue-Green / Canary] |
| Rollback | Automatic on health check failure |
| Zero Downtime | Yes |

---

## Environment Variables

### Variable Categories

#### Application Config
```bash
# Application
NODE_ENV=production
APP_NAME=[Application Name]
APP_URL=https://[domain].com
API_URL=https://api.[domain].com
APP_VERSION=1.0.0

# Server
PORT=3000
HOST=0.0.0.0

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
```

#### Database
```bash
# MongoDB
MONGODB_URI=mongodb+srv://[user]:[pass]@[cluster]/[dbname]?retryWrites=true&w=majority
MONGODB_DB_NAME=[database_name]

# Redis
REDIS_URL=redis://[host]:6379
REDIS_PASSWORD=[if required]
```

#### Authentication
```bash
# JWT
JWT_ACCESS_SECRET=[32+ char random string]
JWT_REFRESH_SECRET=[different 32+ char random string]
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Session
SESSION_SECRET=[32+ char random string]

# OAuth (if enabled)
GOOGLE_CLIENT_ID=[client-id]
GOOGLE_CLIENT_SECRET=[client-secret]
```

#### Third-Party Services
```bash
# Email
SENDGRID_API_KEY=SG.[key]
EMAIL_FROM=noreply@[domain].com

# Payments
STRIPE_SECRET_KEY=sk_live_[key]
STRIPE_WEBHOOK_SECRET=whsec_[key]
STRIPE_PUBLISHABLE_KEY=pk_live_[key]

# Storage
AWS_ACCESS_KEY_ID=[key]
AWS_SECRET_ACCESS_KEY=[secret]
AWS_REGION=[region]
AWS_S3_BUCKET=[bucket]

# Error Tracking
SENTRY_DSN=[dsn]

# Analytics
MIXPANEL_TOKEN=[token]
```

### Environment Variable Management

#### Local Development
```bash
# .env.local (git-ignored)
NODE_ENV=development
# ... all variables
```

#### Staging/Production
- Store in platform's secret management
- Use secret rotation where possible
- Audit access to secrets
- Never commit secrets to git

### Required vs Optional Variables
| Variable | Required | Default |
|----------|----------|---------|
| `NODE_ENV` | Yes | - |
| `MONGODB_URI` | Yes | - |
| `JWT_ACCESS_SECRET` | Yes | - |
| `REDIS_URL` | No | - (falls back to memory) |
| `SENTRY_DSN` | No | - (disables error tracking) |

---

## Docker Configuration

### Docker Compose (Development)
```yaml
# docker-compose.yml
version: '3.8'

services:
  frontend:
    build:
      context: ./Frontend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./Frontend:/app
      - /app/node_modules
    environment:
      - VITE_API_URL=http://localhost:3001/api
    depends_on:
      - api

  api:
    build:
      context: ./Backend
      dockerfile: Dockerfile.dev
    ports:
      - "3001:3000"
    volumes:
      - ./Backend:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/[dbname]
      - REDIS_URL=redis://redis:6379
    depends_on:
      - mongodb
      - redis

  mongodb:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      - MONGO_INITDB_DATABASE=[dbname]

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mongodb_data:
  redis_data:
```

### Production Docker Images

#### Frontend Dockerfile
```dockerfile
# Frontend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### Backend Dockerfile
```dockerfile
# Backend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine

WORKDIR /app
RUN apk add --no-cache tini
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force
COPY --from=builder /app/dist ./dist

USER node
EXPOSE 3000
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

---

## Health Checks & Monitoring

### Health Check Endpoints
| Endpoint | Purpose | Response |
|----------|---------|----------|
| `GET /health` | Basic health | `{ status: 'ok' }` |
| `GET /health/ready` | Readiness probe | Checks DB, cache |
| `GET /health/live` | Liveness probe | Simple response |

### Health Check Configuration
```typescript
// Health check response
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00Z",
  "checks": {
    "database": { "status": "up", "latency": 5 },
    "cache": { "status": "up", "latency": 1 },
    "storage": { "status": "up" }
  }
}
```

### Monitoring Stack
| Component | Tool |
|-----------|------|
| Metrics | [Prometheus / Datadog / CloudWatch] |
| Logging | [Loki / Datadog / CloudWatch Logs] |
| Tracing | [Jaeger / Datadog APM / AWS X-Ray] |
| Alerting | [PagerDuty / Opsgenie / Slack] |

### Key Metrics to Monitor
| Metric | Alert Threshold |
|--------|----------------|
| Response Time (P95) | > 500ms |
| Error Rate | > 1% |
| CPU Usage | > 80% |
| Memory Usage | > 85% |
| Database Connections | > 80% of pool |
| Queue Length | > 1000 |
| Disk Usage | > 90% |

### Alert Configuration
| Severity | Response Time | Examples |
|----------|--------------|----------|
| Critical | < 5 minutes | Service down, data loss risk |
| High | < 30 minutes | High error rate, degraded performance |
| Medium | < 2 hours | Elevated latency, capacity warnings |
| Low | Next business day | Non-urgent issues |

---

## Backup & Disaster Recovery

### Database Backups
| Setting | Value |
|---------|-------|
| Backup Frequency | [Continuous / Daily / Hourly] |
| Retention Period | [7-30 days] |
| Cross-region Replication | [Yes/No] |
| Point-in-time Recovery | [Yes/No] |
| Recovery Window | [24 hours - 7 days] |

### Recovery Objectives
| Metric | Target |
|--------|--------|
| RTO (Recovery Time Objective) | [< 1 hour / < 4 hours / < 24 hours] |
| RPO (Recovery Point Objective) | [< 1 minute / < 1 hour / < 24 hours] |

### Disaster Recovery Plan
1. **Incident Detection**: Automated monitoring alerts
2. **Assessment**: Determine scope and impact
3. **Communication**: Notify stakeholders
4. **Recovery**: Execute recovery procedures
5. **Verification**: Validate system functionality
6. **Post-mortem**: Document and improve

---

## Scaling Configuration

### Auto-scaling Rules
| Metric | Scale Up | Scale Down | Cooldown |
|--------|----------|------------|----------|
| CPU | > 70% for 3 min | < 30% for 10 min | 5 min |
| Memory | > 80% for 3 min | < 40% for 10 min | 5 min |
| Requests/sec | > 1000 for 1 min | < 200 for 10 min | 3 min |

### Resource Limits
| Environment | CPU | Memory | Replicas |
|-------------|-----|--------|----------|
| Development | 0.5 | 512MB | 1 |
| Staging | 1 | 1GB | 2 |
| Production | 2 | 2GB | 3-10 |

---

## Security Hardening

### Container Security
- [ ] Run as non-root user
- [ ] Use minimal base images
- [ ] Scan images for vulnerabilities
- [ ] Sign images
- [ ] Use read-only root filesystem
- [ ] Drop all capabilities

### Network Security
- [ ] Use private subnets for services
- [ ] Configure security groups/firewalls
- [ ] Enable TLS everywhere
- [ ] Use VPC peering for databases
- [ ] Implement WAF (Web Application Firewall)

### Secret Management
- [ ] Use platform secret management
- [ ] Rotate secrets regularly
- [ ] Audit secret access
- [ ] Never log secrets
- [ ] Use separate secrets per environment

---

## Deployment Checklist

### Pre-deployment
- [ ] All tests passing
- [ ] Code review approved
- [ ] Security scan completed
- [ ] Documentation updated
- [ ] Database migrations tested
- [ ] Feature flags configured

### Deployment
- [ ] Deploy to staging
- [ ] Run smoke tests
- [ ] Deploy to production
- [ ] Verify health checks
- [ ] Monitor error rates
- [ ] Check performance metrics

### Post-deployment
- [ ] Verify functionality
- [ ] Monitor for 30 minutes
- [ ] Update status page
- [ ] Notify stakeholders
- [ ] Document changes
