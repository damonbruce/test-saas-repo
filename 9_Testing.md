# Testing Strategy & Requirements

## Overview

This document defines the testing strategy, test requirements, coverage targets, and quality standards for the application.

---

## Testing Philosophy

### Testing Pyramid
```
          /\
         /  \        E2E Tests (10%)
        /────\       - Critical user flows
       /      \      - Happy paths
      /────────\     Integration Tests (20%)
     /          \    - API endpoints
    /────────────\   - Service interactions
   /              \  Unit Tests (70%)
  /────────────────\ - Business logic
 /                  \- Utility functions
──────────────────────
```

### Coverage Targets
| Test Type | Minimum Coverage | Target Coverage |
|-----------|-----------------|-----------------|
| Unit Tests | 70% | 85% |
| Integration Tests | 60% | 75% |
| E2E Tests | Critical paths | All user flows |
| Overall | 75% | 85% |

---

## Testing Tools & Frameworks

### Backend Testing Stack
| Tool | Purpose | Version |
|------|---------|---------|
| Jest | Test runner & assertions | 29.x |
| Supertest | HTTP assertions | 6.x |
| MongoDB Memory Server | In-memory database | 9.x |
| Faker | Test data generation | 8.x |
| nock | HTTP mocking | 13.x |

### Frontend Testing Stack
| Tool | Purpose | Version |
|------|---------|---------|
| Vitest | Test runner | 1.x |
| React Testing Library | Component testing | 14.x |
| MSW (Mock Service Worker) | API mocking | 2.x |
| Playwright | E2E testing | 1.x |
| Axe-core | Accessibility testing | 4.x |

---

## Test File Structure

### Backend Test Structure
```
/Backend
├── /src
│   ├── /services
│   │   ├── user.service.ts
│   │   └── user.service.test.ts    # Co-located unit tests
│   └── /controllers
│       ├── user.controller.ts
│       └── user.controller.test.ts
├── /tests
│   ├── /unit                        # Additional unit tests
│   ├── /integration                 # API integration tests
│   │   ├── /auth
│   │   │   ├── login.test.ts
│   │   │   ├── register.test.ts
│   │   │   └── password-reset.test.ts
│   │   └── /users
│   │       ├── crud.test.ts
│   │       └── profile.test.ts
│   ├── /fixtures                    # Test data
│   │   ├── users.ts
│   │   └── index.ts
│   ├── /helpers                     # Test utilities
│   │   ├── setup.ts
│   │   ├── teardown.ts
│   │   └── factories.ts
│   └── jest.setup.ts
└── jest.config.js
```

### Frontend Test Structure
```
/Frontend
├── /src
│   ├── /components
│   │   ├── Button
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx      # Component tests
│   │   │   └── Button.stories.tsx   # Storybook (optional)
│   │   └── Form
│   │       ├── LoginForm.tsx
│   │       └── LoginForm.test.tsx
│   └── /hooks
│       ├── useAuth.ts
│       └── useAuth.test.ts
├── /tests
│   ├── /e2e                         # Playwright tests
│   │   ├── auth.spec.ts
│   │   ├── dashboard.spec.ts
│   │   └── admin.spec.ts
│   ├── /integration                 # Feature integration tests
│   └── /mocks
│       └── handlers.ts              # MSW handlers
└── vitest.config.ts
```

---

## Unit Testing Requirements

### What to Unit Test
- Business logic functions
- Utility/helper functions
- Data transformations
- Validation logic
- State management (reducers, selectors)
- Custom hooks
- Service methods

### Unit Test Standards
```typescript
// Example unit test structure
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a user with valid data', async () => {
      // Arrange
      const userData = { email: 'test@example.com', password: 'Pass123!' };
      
      // Act
      const result = await userService.createUser(userData);
      
      // Assert
      expect(result).toHaveProperty('id');
      expect(result.email).toBe(userData.email);
    });

    it('should throw ValidationError for invalid email', async () => {
      // Arrange
      const userData = { email: 'invalid', password: 'Pass123!' };
      
      // Act & Assert
      await expect(userService.createUser(userData))
        .rejects
        .toThrow(ValidationError);
    });

    it('should hash password before storing', async () => {
      // ...
    });
  });
});
```

### Unit Test Naming Convention
```
[method/function name]
  - should [expected behavior] when [condition]
  - should throw [error type] when [condition]
  - should return [value type] for [input description]
```

---

## Integration Testing Requirements

### API Integration Tests

#### Authentication Endpoints
| Endpoint | Test Cases |
|----------|------------|
| `POST /auth/register` | Valid registration, duplicate email, invalid data, weak password |
| `POST /auth/login` | Valid credentials, invalid password, non-existent user, locked account |
| `POST /auth/logout` | Valid logout, invalid token, already logged out |
| `POST /auth/refresh` | Valid refresh, expired token, revoked token |
| `POST /auth/forgot-password` | Existing email, non-existent email, rate limiting |
| `POST /auth/reset-password` | Valid token, expired token, invalid token, weak password |
| `POST /auth/verify-email` | Valid token, expired token, already verified |

#### User Endpoints
| Endpoint | Test Cases |
|----------|------------|
| `GET /users` | Pagination, filtering, sorting, authorization |
| `GET /users/:id` | Existing user, non-existent user, authorization |
| `POST /users` | Valid creation, duplicate email, validation errors |
| `PUT /users/:id` | Valid update, partial update, authorization, not found |
| `DELETE /users/:id` | Soft delete, hard delete, authorization, not found |
| `GET /users/profile` | Authenticated, unauthenticated |
| `PUT /users/profile` | Valid update, validation errors |
| `PUT /users/password` | Correct old password, incorrect old password |

### Integration Test Template
```typescript
// Example: Login integration test
describe('POST /api/v1/auth/login', () => {
  let app: Express;
  let testUser: User;

  beforeAll(async () => {
    app = await createTestApp();
    testUser = await createTestUser({
      email: 'test@example.com',
      password: 'Password123!'
    });
  });

  afterAll(async () => {
    await cleanupTestData();
    await closeTestApp();
  });

  describe('with valid credentials', () => {
    it('should return 200 and tokens', async () => {
      const response = await request(app)
        .post('/api/v1/auth/login')
        .send({
          email: 'test@example.com',
          password: 'Password123!'
        });

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data).toHaveProperty('accessToken');
      expect(response.body.data).toHaveProperty('refreshToken');
      expect(response.body.data.user.email).toBe('test@example.com');
    });

    it('should update lastLoginAt', async () => {
      await request(app)
        .post('/api/v1/auth/login')
        .send({
          email: 'test@example.com',
          password: 'Password123!'
        });

      const updatedUser = await User.findById(testUser.id);
      expect(updatedUser.lastLoginAt).toBeDefined();
    });
  });

  describe('with invalid credentials', () => {
    it('should return 401 for wrong password', async () => {
      const response = await request(app)
        .post('/api/v1/auth/login')
        .send({
          email: 'test@example.com',
          password: 'WrongPassword!'
        });

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
      expect(response.body.error.code).toBe('UNAUTHORIZED');
    });

    it('should increment failed login attempts', async () => {
      // ...
    });
  });

  describe('with locked account', () => {
    it('should return 423 when account is locked', async () => {
      // ...
    });
  });
});
```

---

## E2E Testing Requirements

### Critical User Flows to Test
| Flow | Priority | Test Scenarios |
|------|----------|----------------|
| Registration | High | Complete signup, with OAuth, validation errors |
| Login | High | Email/password, OAuth, remember me, 2FA |
| Password Reset | High | Request, reset, expired link |
| Dashboard Access | High | Load, navigation, data display |
| Profile Management | Medium | View, edit, change password |
| Subscription | High | Sign up, upgrade, downgrade, cancel |
| Admin User Management | Medium | CRUD operations, role changes |

### E2E Test Template (Playwright)
```typescript
// Example: User registration E2E test
import { test, expect } from '@playwright/test';

test.describe('User Registration', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/register');
  });

  test('should complete registration successfully', async ({ page }) => {
    // Fill registration form
    await page.fill('[data-testid="firstName"]', 'John');
    await page.fill('[data-testid="lastName"]', 'Doe');
    await page.fill('[data-testid="email"]', `test-${Date.now()}@example.com`);
    await page.fill('[data-testid="password"]', 'SecurePass123!');
    await page.fill('[data-testid="confirmPassword"]', 'SecurePass123!');
    
    // Accept terms
    await page.check('[data-testid="acceptTerms"]');
    
    // Submit
    await page.click('[data-testid="submitButton"]');
    
    // Verify redirect to verification page
    await expect(page).toHaveURL(/\/verify-email/);
    await expect(page.locator('h1')).toContainText('Check your email');
  });

  test('should show validation errors for invalid data', async ({ page }) => {
    await page.fill('[data-testid="email"]', 'invalid-email');
    await page.fill('[data-testid="password"]', 'weak');
    await page.click('[data-testid="submitButton"]');
    
    await expect(page.locator('[data-testid="email-error"]'))
      .toContainText('valid email');
    await expect(page.locator('[data-testid="password-error"]'))
      .toContainText('at least 8 characters');
  });

  test('should show error for existing email', async ({ page }) => {
    // Pre-create user
    await createTestUser({ email: 'existing@example.com' });
    
    await page.fill('[data-testid="email"]', 'existing@example.com');
    // ... fill other fields
    await page.click('[data-testid="submitButton"]');
    
    await expect(page.locator('[data-testid="form-error"]'))
      .toContainText('already registered');
  });
});
```

### E2E Test Configuration (Playwright)
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html'],
    ['junit', { outputFile: 'test-results/e2e-results.xml' }]
  ],
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## Component Testing (Frontend)

### Component Test Standards
```typescript
// Example: LoginForm component test
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from './LoginForm';

describe('LoginForm', () => {
  const mockOnSubmit = jest.fn();
  const user = userEvent.setup();

  beforeEach(() => {
    mockOnSubmit.mockClear();
  });

  it('renders email and password fields', () => {
    render(<LoginForm onSubmit={mockOnSubmit} />);
    
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/password/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /sign in/i })).toBeInTheDocument();
  });

  it('calls onSubmit with form data when valid', async () => {
    render(<LoginForm onSubmit={mockOnSubmit} />);
    
    await user.type(screen.getByLabelText(/email/i), 'test@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /sign in/i }));
    
    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
        password: 'password123'
      });
    });
  });

  it('shows validation error for invalid email', async () => {
    render(<LoginForm onSubmit={mockOnSubmit} />);
    
    await user.type(screen.getByLabelText(/email/i), 'invalid');
    await user.click(screen.getByRole('button', { name: /sign in/i }));
    
    expect(await screen.findByText(/valid email/i)).toBeInTheDocument();
    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it('disables submit button while loading', () => {
    render(<LoginForm onSubmit={mockOnSubmit} isLoading />);
    
    expect(screen.getByRole('button', { name: /signing in/i })).toBeDisabled();
  });
});
```

---

## Accessibility Testing

### Automated Accessibility Checks
```typescript
// Using axe-core with Playwright
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Accessibility', () => {
  test('home page should have no accessibility violations', async ({ page }) => {
    await page.goto('/');
    
    const accessibilityScanResults = await new AxeBuilder({ page }).analyze();
    
    expect(accessibilityScanResults.violations).toEqual([]);
  });

  test('login page should have no accessibility violations', async ({ page }) => {
    await page.goto('/login');
    
    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
      .analyze();
    
    expect(accessibilityScanResults.violations).toEqual([]);
  });
});
```

### Accessibility Checklist
- [ ] All images have alt text
- [ ] Form fields have labels
- [ ] Color contrast meets WCAG AA
- [ ] Keyboard navigation works
- [ ] Focus indicators visible
- [ ] Skip links present
- [ ] ARIA attributes correct
- [ ] Heading hierarchy proper
- [ ] Error messages announced
- [ ] Loading states announced

---

## Test Data Management

### Test Factories
```typescript
// factories.ts
import { faker } from '@faker-js/faker';

export const createUserData = (overrides = {}) => ({
  email: faker.internet.email(),
  password: 'TestPass123!',
  firstName: faker.person.firstName(),
  lastName: faker.person.lastName(),
  role: 'user',
  status: 'active',
  ...overrides
});

export const createTestUser = async (overrides = {}) => {
  const userData = createUserData(overrides);
  return await User.create(userData);
};

export const createAuthenticatedAgent = async (app, user = null) => {
  const testUser = user || await createTestUser();
  const loginResponse = await request(app)
    .post('/api/v1/auth/login')
    .send({ email: testUser.email, password: 'TestPass123!' });
  
  const agent = request.agent(app);
  agent.set('Authorization', `Bearer ${loginResponse.body.data.accessToken}`);
  
  return { agent, user: testUser };
};
```

### Test Database Setup
```typescript
// setup.ts
import { MongoMemoryServer } from 'mongodb-memory-server';
import mongoose from 'mongoose';

let mongoServer: MongoMemoryServer;

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  await mongoose.connect(mongoServer.getUri());
});

afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});

afterEach(async () => {
  const collections = mongoose.connection.collections;
  for (const key in collections) {
    await collections[key].deleteMany({});
  }
});
```

---

## Performance Testing

### Load Testing (k6)
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up
    { duration: '5m', target: 100 }, // Steady
    { duration: '2m', target: 200 }, // Peak
    { duration: '2m', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],   // Error rate under 1%
  },
};

export default function () {
  const response = http.get('https://api.domain.com/health');
  
  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

### Performance Benchmarks
| Metric | Target | Maximum |
|--------|--------|---------|
| API Response Time (P50) | < 100ms | 200ms |
| API Response Time (P95) | < 300ms | 500ms |
| API Response Time (P99) | < 500ms | 1000ms |
| Page Load Time | < 2s | 3s |
| Time to Interactive | < 3s | 5s |
| Largest Contentful Paint | < 2.5s | 4s |

---

## Security Testing

### Security Test Checklist
- [ ] SQL/NoSQL injection testing
- [ ] XSS vulnerability testing
- [ ] CSRF protection verification
- [ ] Authentication bypass attempts
- [ ] Authorization bypass attempts
- [ ] Rate limiting verification
- [ ] Input validation testing
- [ ] File upload security
- [ ] Sensitive data exposure
- [ ] Security headers present

### Security Test Examples
```typescript
describe('Security Tests', () => {
  describe('NoSQL Injection', () => {
    it('should prevent NoSQL injection in login', async () => {
      const response = await request(app)
        .post('/api/v1/auth/login')
        .send({
          email: { $gt: '' },
          password: { $gt: '' }
        });
      
      expect(response.status).toBe(400);
    });
  });

  describe('XSS Prevention', () => {
    it('should sanitize user input', async () => {
      const { agent } = await createAuthenticatedAgent(app);
      
      const response = await agent
        .put('/api/v1/users/profile')
        .send({
          firstName: '<script>alert("xss")</script>'
        });
      
      expect(response.body.data.firstName).not.toContain('<script>');
    });
  });
});
```

---

## CI/CD Test Integration

### GitHub Actions Test Workflow
```yaml
name: Tests

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run test:unit -- --coverage
      - uses: codecov/codecov-action@v3

  integration-tests:
    runs-on: ubuntu-latest
    services:
      mongodb:
        image: mongo:7
        ports:
          - 27017:27017
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run test:integration

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Test Reporting

### Coverage Reports
- Generate HTML coverage reports
- Upload to Codecov/Coveralls
- Fail builds below threshold
- Track coverage trends

### Test Results
- JUnit XML for CI integration
- HTML reports for review
- Slack notifications for failures
- Dashboard for metrics
