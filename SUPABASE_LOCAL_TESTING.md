# Supabase Local Testing Setup

## Prerequisites
- Docker Desktop installed and running
- Supabase CLI installed: `npm install -g supabase`

## Setup Local Supabase Instance

### 1. Initialize Supabase
```bash
supabase init
```

### 2. Start Local Supabase
```bash
supabase start
```

This starts:
- PostgreSQL database (port 54322)
- Studio UI (http://localhost:54323)
- API Gateway (http://localhost:54321)
- Auth server
- Storage server

### 3. Get Local Credentials
```bash
supabase status
```

Copy the `anon key` and `service_role key` for testing.

### 4. Environment Variables for Testing
Create `.env.test`:
```
VITE_SUPABASE_URL=http://localhost:54321
VITE_SUPABASE_ANON_KEY=<your-local-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key>
```

## Database Migrations

### Apply Existing Schema
```bash
supabase db pull
supabase db push
```

### Reset Database Between Tests
```bash
supabase db reset
```

## Running Integration Tests

```bash
# Run with local Supabase
npm run test:integration

# Run E2E with local backend
npm run test:e2e:local
```

## Stopping Local Instance
```bash
supabase stop
```
