---
name: codershub-edge-functions
description: >
  Sub-skill for writing Supabase Edge Functions at CodersHub. Use when
  automating tasks, handling webhooks, running scheduled jobs, or building
  serverless logic. Trigger on: "edge function", "cron job", "scheduled task",
  "automation", "serverless function", "Supabase function", "webhook handler",
  "background job".
---
# Supabase Edge Functions Sub-Skill
## Function Location
`supabase/functions/<function-name>/index.ts`

## Cron Jobs (supabase/config.toml)
```toml
[functions.daily-standup-reminder]
schedule = "0 7 * * 1-5"  # 8am WAT (UTC+1) Mon–Fri

[functions.overdue-task-alert]
schedule = "0 9 * * *"    # 10am WAT daily

[functions.weekly-kpi-digest]
schedule = "0 16 * * 5"   # 5pm WAT Friday
```
## Edge Function Template
```typescript
// supabase/functions/daily-standup-reminder/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async () => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )
  // your logic here
  return new Response('ok', { status: 200 })
})
```
## Available Functions
- `daily-standup-reminder` → Slack message to all arm channels
- `overdue-task-alert` → notify assignee + COO of overdue P0/P1 tasks
- `weekly-kpi-digest` → generate + send KPI summary to CEO/COO
- `new-lead-router` → auto-assign CRM leads to correct arm
- `cohort-deadline-reminder` → WhatsApp students 24h before assignment due
- `payment-receipt-sender` → email/WhatsApp receipt after payment confirmed
