---
description: Backend standards for El Espía del Día — Supabase, PostgreSQL 17, Edge Functions (Deno), RLS policies, migrations, and testing
globs: ["supabase/**/*.ts", "supabase/**/*.sql", "tests/**/*.test.ts"]
alwaysApply: true
---

# Backend Standards — El Espía del Día

## Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Supabase | latest | Database, Auth, Realtime, Edge Functions host |
| PostgreSQL | 17 | Primary database |
| @supabase/supabase-js | ^2.0.0 | Client SDK (used in tests and mobile) |
| Deno + TypeScript | latest | Edge Function runtime |
| Jest | ^29.0.0 | Test runner |
| ts-jest | ^29.0.0 | TypeScript adapter for Jest |
| supabase CLI | ^2.101.0 | Local dev, migrations, function deployment |

## Architecture Decision: Supabase vs. Edge Functions

**Mobile talks directly to Supabase for everything EXCEPT:**

| Operation | Where it runs | Why |
|---|---|---|
| CRUD on groups, members, answers, votes | Direct Supabase client | Supabase handles it natively with RLS |
| Realtime subscriptions | Direct Supabase Realtime | Built-in |
| **Spy selection (`create-round`)** | **Edge Function** | Server-side randomness — must never run in mobile |
| **Reveal + point calculation (`close-round`)** | **Edge Function** | Requires full round state, atomic updates |

Never add Edge Functions for operations that Supabase handles natively.

## Local Development Ports

```
API (Supabase REST):   http://127.0.0.1:54321
Database (PostgreSQL): http://127.0.0.1:54322
Supabase Studio:       http://127.0.0.1:54323
Email testing:         http://127.0.0.1:54324
```

## Edge Functions

### File Structure

```
supabase/
├── functions/
│   ├── create-round/
│   │   └── index.ts
│   └── close-round/
│       └── index.ts
├── migrations/
│   └── YYYYMMDDHHMMSS_description.sql
├── seed.sql
└── config.toml
```

### Edge Function Pattern

```typescript
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

Deno.serve(async (req: Request) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const authHeader = req.headers.get('Authorization')
    if (!authHeader) {
      return new Response(JSON.stringify({ error: 'UNAUTHORIZED' }), {
        status: 401,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    // Verify caller identity
    const { data: { user }, error: authError } = await supabase.auth.getUser(
      authHeader.replace('Bearer ', '')
    )
    if (authError || !user) {
      return new Response(JSON.stringify({ error: 'UNAUTHORIZED' }), {
        status: 401,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    const body = await req.json()

    // ... business logic

    return new Response(JSON.stringify({ success: true, data: {} }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (error) {
    return new Response(JSON.stringify({ error: 'INTERNAL_ERROR' }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

### Edge Function Rules

- Always use `SUPABASE_SERVICE_ROLE_KEY` inside Edge Functions (bypasses RLS intentionally)
- Always verify the caller's identity via `auth.getUser()` from the Bearer token
- Always handle `OPTIONS` for CORS preflight
- Return domain error codes as strings (e.g., `GROUP_FULL`, `CANNOT_LEAVE`), not generic messages
- Use ES modules (`import`/`export`), never CommonJS

## Migrations

### File Naming

```
supabase/migrations/YYYYMMDDHHMMSS_short_description.sql
```

### Migration Pattern

```sql
-- Enable UUID extension if not present
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create table
CREATE TABLE groups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(30) NOT NULL CHECK (char_length(name) >= 3),
  invite_code VARCHAR(6) NOT NULL UNIQUE CHECK (invite_code ~ '^[A-Z]{6}$'),
  creator_id UUID NOT NULL REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_groups_invite_code ON groups(invite_code);
CREATE INDEX idx_groups_creator_id ON groups(creator_id);
```

### Migration Rules

- Each migration is append-only — never modify an existing migration
- Use `IF NOT EXISTS` / `IF EXISTS` guards for idempotency
- Always add indexes for foreign keys and frequently queried fields
- Constraints in SQL are preferred over application-level validation for structural invariants

## Row Level Security (RLS)

### Pattern

```sql
-- Enable RLS on every table
ALTER TABLE groups ENABLE ROW LEVEL SECURITY;

-- Users can only see groups they belong to
CREATE POLICY "members_see_their_groups"
ON groups FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM group_members
    WHERE group_members.group_id = groups.id
    AND group_members.user_id = auth.uid()
  )
);

-- Users can only insert rows for themselves
CREATE POLICY "users_insert_own_membership"
ON group_members FOR INSERT
WITH CHECK (user_id = auth.uid());
```

### RLS Rules

- Enable RLS on every table
- Use `auth.uid()` (returns UUID) for identity checks — never trust client-supplied user IDs
- Service role (Edge Functions) bypasses RLS — this is intentional and correct
- Never expose `spy_user_id` via SELECT policies while `status NOT IN ('reveal', 'closed')`

### Critical: Hiding `spy_user_id`

```sql
-- Rounds: hide spy_user_id when round is active
CREATE POLICY "members_see_active_rounds"
ON rounds FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM group_members
    WHERE group_members.group_id = rounds.group_id
    AND group_members.user_id = auth.uid()
  )
);
```

The mobile client must also never request or display `spy_user_id` when round status is `answering` or `voting`. Omit the column in queries during those states.

## Testing

### Test Setup

Tests run Jest against the local Supabase instance (port 54322). No mocks for the database layer — use real Supabase locally.

```typescript
// tests/setup.ts
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.SUPABASE_URL ?? 'http://127.0.0.1:54321',
  process.env.SUPABASE_ANON_KEY ?? 'your-local-anon-key'
)
```

### Test Structure

```typescript
describe('[Spec XX] Feature name', () => {
  beforeEach(async () => {
    // seed or clean up test data
  })

  it('retorna GROUP_FULL si el grupo tiene 10 miembros', async () => {
    // Arrange
    // Act
    // Assert
  })
})
```

### Test Rules

- Test names and `describe` blocks in Spanish (domain language)
- Test file location: `tests/spec-XX-name.test.ts`
- Use the real local Supabase instance — no database mocks
- Each test should be independent (clean state in `beforeEach`)
- Test the spec's happy path, error cases, and edge cases exactly as written in the spec

### Running Tests

```bash
supabase start          # must be running first
npm test                # from repo root
npm run test:watch
```

## Coding Conventions

- ES modules (`import`/`export`), never `require()`
- `async`/`await`, never `.then()` chains
- Explicit return types on all functions
- Never use `any` — use `unknown` or define proper types
- Error codes as string constants (e.g., `'GROUP_FULL'`), not magic strings scattered in code

## Error Response Format

```typescript
// Success
{ success: true, data: { ... } }

// Error  
{ error: 'ERROR_CODE' }  // e.g., 'GROUP_FULL', 'CANNOT_LEAVE', 'UNAUTHORIZED'
```

## Security Rules

- Never commit `.env` files
- Never commit `SUPABASE_SERVICE_ROLE_KEY` or `SUPABASE_ANON_KEY` for production
- `EXPO_PUBLIC_*` variables are intentionally public (they are the Supabase anon key — safe by design with RLS)
- All sensitive operations go through Edge Functions with server-side auth verification

## Development Commands

```bash
supabase start                          # start local Supabase
supabase stop                           # stop local Supabase
supabase db reset                       # reset DB + run all migrations + seed
supabase functions serve                # serve Edge Functions locally
supabase functions serve create-round   # serve specific function
supabase functions deploy create-round  # deploy to prod
supabase migration new description      # create new migration file
```
