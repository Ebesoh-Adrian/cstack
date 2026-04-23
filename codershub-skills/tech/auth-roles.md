---
name: codershub-auth-roles
description: >
  Sub-skill for authentication, authorization, and role management at CodersHub.
  Use when implementing login flows, protecting routes, checking permissions,
  setting up Supabase Auth, JWT claims, or managing user roles.
  Trigger on: "auth", "login", "signup", "protected route", "permissions",
  "roles", "JWT", "session", "middleware", "access control".
---
# Auth & Roles Sub-Skill
## Role Hierarchy
`super_admin > arm_admin > mentor > founder > student > guest`
## Adding JWT Claims (Supabase DB function)
```sql
CREATE OR REPLACE FUNCTION auth.custom_access_token_hook(event jsonb)
RETURNS jsonb AS $$
DECLARE claims jsonb; user_role text;
BEGIN
  SELECT role INTO user_role FROM public.profiles WHERE user_id = (event->>'user_id')::uuid;
  claims := event->'claims';
  claims := jsonb_set(claims, '{role}', to_jsonb(user_role));
  RETURN jsonb_set(event, '{claims}', claims);
END;
$$ LANGUAGE plpgsql;
```
## Route Protection (Next.js middleware)
```typescript
// packages/auth/middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
export async function middleware(req: NextRequest) {
  const supabase = createMiddlewareClient({ req, res })
  const { data: { session } } = await supabase.auth.getSession()
  if (!session) return NextResponse.redirect('/login')
}
```
## Role Check in Components
```typescript
import { useUser } from '@/packages/auth/hooks'
const { role } = useUser()
if (role !== 'arm_admin') return <Forbidden />
```
