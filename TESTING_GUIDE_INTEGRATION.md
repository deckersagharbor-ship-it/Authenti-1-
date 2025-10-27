# Integration & E2E Testing Guide

## Overview
This guide covers database integration tests, API workflow tests, and complete user flow E2E tests.

## Setup

### 1. Install Supabase CLI
```bash
npm install -g supabase
```

### 2. Start Local Supabase
```bash
npm run supabase:start
```

### 3. Get Local Credentials
```bash
supabase status
```

### 4. Create .env.test
```
VITE_SUPABASE_URL=http://localhost:54321
VITE_SUPABASE_ANON_KEY=<local-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<local-service-role-key>
```

## Running Tests

### Unit Tests (Fast, No DB)
```bash
npm run test
```

### Integration Tests (With Local DB)
```bash
npm run test:integration
```

### E2E Tests (Full User Flows)
```bash
npm run test:e2e
```

### E2E with Local Backend
```bash
npm run test:e2e:local
```

## Test Types

### 1. Integration Tests
Test database operations, auth flows, file uploads:
- `*.integration.test.tsx` files
- Use `testDb` helper from `src/test/dbHelpers.ts`
- Clean up data with `cleanupTestData()`

### 2. E2E Tests
Test complete user workflows:
- `e2e/*.spec.ts` files
- Swipe → Match → Message flow
- Profile creation → Verification flow
- Payment → Premium features flow

## Writing Integration Tests

```typescript
import { cleanupTestData, seedTestProfile } from '@/test/dbHelpers';
import { createTestProfile } from '@/test/testData';

describe('Feature Integration', () => {
  beforeEach(async () => {
    await cleanupTestData();
  });

  it('should interact with database', async () => {
    const profile = await seedTestProfile(createTestProfile('user-id'));
    // Test logic
  });
});
```

## Best Practices
- Always clean up test data
- Use test data generators
- Mock external APIs
- Test error scenarios
- Verify database state changes
