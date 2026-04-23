---
name: codershub-incident-response
description: >
  Sub-skill for handling production incidents at CodersHub. Use when something
  breaks in production, a service is down, payments fail, or data issues arise.
  Trigger on: "production down", "incident", "outage", "bug in production",
  "payment failing", "users can't login", "site down", "critical bug", "data
  issue", "rollback".
---
# Incident Response Sub-Skill
## Severity Levels
| Level | Example | Response Time |
|---|---|---|
| P0 — Critical | All users locked out, payment system down | 15 min |
| P1 — High | One arm inaccessible, data not saving | 1 hour |
| P2 — Medium | Slow performance, minor feature broken | 4 hours |
| P3 — Low | UI bug, typo in production | Next sprint |

## Incident Response Steps
1. **Detect**: Alert from monitoring / user report → Slack `#incidents`
2. **Triage**: Assess severity (P0–P3) → assign incident commander (COO for P0/P1)
3. **Communicate**: Post in `#incidents`: "We are investigating [issue] affecting [arm]"
4. **Fix or Rollback**: Fix forward OR `vercel rollback` to last stable deploy
5. **Verify**: Confirm fix with 5-minute monitoring window
6. **Communicate resolution**: Update `#incidents` + WhatsApp if users affected
7. **Post-mortem**: Within 24h for P0/P1 — document in `docs/post-mortems/`

## Rollback Commands
```bash
# Vercel rollback
vercel rollback --scope codershublabs

# Supabase migration rollback
pnpm db:rollback  # reverts last migration

# Check what's deployed
vercel ls --scope codershublabs
```
## Key Monitoring Signals
- Vercel deployment errors → GitHub Actions notification
- Supabase error rate spike → Supabase dashboard alerts
- Payment webhook failures → Stripe/CinetPay dashboard
- High API error rate → check `api_logs` table in Supabase
