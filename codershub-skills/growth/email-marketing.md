---
name: codershub-email-marketing
description: >
  Sub-skill for email marketing at CodersHub using Resend. Use when creating
  email campaigns, designing email templates, managing lists, or writing
  newsletters. Trigger on: "email campaign", "newsletter", "email template",
  "Resend", "email list", "email marketing", "drip campaign", "email sequence".
---
# Email Marketing Sub-Skill
## Email Types
| Type | Trigger | Frequency |
|---|---|---|
| Welcome email | New signup | Once |
| Enrollment confirmation | Payment success | Once |
| Weekly newsletter | Scheduled | Weekly (Tuesdays) |
| Cohort announcement | New cohort open | Per cohort |
| Event reminder | 24h before event | Per event |
| Assignment reminder | 24h before deadline | Per assignment |
| Monthly community digest | Scheduled | Monthly |

## Newsletter Structure (Weekly)
```
Subject: [CodersHub Week {N}] — {highlight from the week}

1. This week at CodersHub (2–3 highlights, 1 sentence each)
2. Featured builder story (100 words)
3. Upcoming events (3 max)
4. Opportunity spotlight (1 job/grant/program)
5. Tip of the week (technical or mindset)
6. CTA: Join upcoming cohort / Refer a friend
```
## List Segmentation
- `all_members` — everyone
- `devcore_students` — active cohort participants
- `devcore_graduates` — completed DevCore
- `labs_founders` — incubation participants
- `leads_cold` — inquired, not enrolled
- `leads_warm` — engaged with content, not enrolled

## Email Performance Targets
- Open rate: ≥35% (industry avg for Africa: 25%)
- Click rate: ≥5%
- Unsubscribe rate: <0.5%
- Deliver rate: ≥98% (use Resend + verified domain)
