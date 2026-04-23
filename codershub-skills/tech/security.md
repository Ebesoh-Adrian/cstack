---
name: codershub-security
description: >
  Sub-skill for security practices at CodersHub. Use when reviewing security,
  handling data protection, GDPR/privacy compliance, API security, or
  responding to security incidents. Trigger on: "security", "vulnerability",
  "data protection", "GDPR", "privacy", "API security", "pen test",
  "secret rotation", "access review", "security audit".
---
# Security Sub-Skill
## Security Checklist (every feature)
- [ ] RLS enabled on all new tables
- [ ] Input validation with Zod on all API routes
- [ ] No secrets in code (use env vars only)
- [ ] Rate limiting on public endpoints
- [ ] Auth required on all non-public routes
- [ ] File uploads: validate type + size + scan for malware
- [ ] Payments: webhook signature verification always

## Secrets Rotation Schedule
- Supabase service role key: every 6 months
- Stripe keys: every 6 months
- WhatsApp token: per Meta policy
- Admin API keys: every 3 months
- When a team member leaves: immediately

## Data Privacy (Cameroon + GDPR awareness)
- Minimal data collection — only collect what's necessary
- Users can request their data (`/settings/data`) → export as JSON
- Users can delete their account → hard delete after 30-day grace period
- No selling user data (ever)
- WhatsApp opt-in required before first message

## Common Vulnerabilities to Avoid
- SQL injection → always use Supabase query builder (never raw SQL with user input)
- XSS → React escapes by default; never use `dangerouslySetInnerHTML`
- CSRF → Supabase Auth handles this; use SameSite cookies
- Exposed service role key → NEVER use service role key in client-side code
