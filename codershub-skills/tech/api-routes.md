---
name: codershub-api-routes
description: >
  Sub-skill for the CodersHub shared API layer built with Hono.js. Use when
  adding new API routes, designing endpoints, handling middleware, API
  versioning, or rate limiting. Trigger on: "API route", "endpoint",
  "REST API", "Hono", "API middleware", "rate limit", "API versioning",
  "API handler", "edge function".
---
# API Routes Sub-Skill (Hono.js — apps/api)
## Route Structure
```
apps/api/src/routes/
├── auth/         (login, signup, refresh)
├── devcore/      (cohorts, enrollments, assignments)
├── labs/         (startups, incubation, milestones)
├── hubconnect/   (posts, events, mentorship)
├── payments/     (checkout, webhooks, subscriptions)
├── crm/          (leads, communications)
├── opsdesk/      (tasks, documents)
└── admin/        (team, roles, analytics)
```
## Route Template
```typescript
// apps/api/src/routes/devcore/cohorts.ts
import { Hono } from 'hono'
import { zValidator } from '@hono/zod-validator'
import { authMiddleware } from '@/middleware/auth'
const cohorts = new Hono()
cohorts.use('*', authMiddleware)
cohorts.get('/', async (c) => {
  const supabase = c.get('supabase')
  const { data } = await supabase.from('cohorts').select('*')
  return c.json({ data })
})
export default cohorts
```
## Middleware Stack (in order)
1. CORS (allow portal, web, admin origins)
2. Rate limiting (100 req/min per IP, 1000 req/min per authenticated user)
3. Auth (verify Supabase JWT)
4. Arm check (verify user has access to arm)
5. Request logging (to Supabase `api_logs` table)
## Response Format
```typescript
{ data: T, error: null }           // success
{ data: null, error: { message, code } }  // failure
```
