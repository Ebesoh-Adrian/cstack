---
name: codershub-job-board
description: >
  Sub-skill for the CodersHub job board and opportunities section. Use when
  posting opportunities, managing applications, connecting graduates with
  employers, or building the talent pipeline feature. Trigger on: "job board",
  "opportunity", "hiring", "internship posting", "job posting", "talent",
  "placement", "employer", "graduate placement", "career".
---
# Job Board Sub-Skill
## Opportunity Types
- Full-time job (African tech companies preferred)
- Internship (3–6 months, paid)
- Freelance contract
- Grant / scholarship
- Program (accelerator, fellowship)

## Post Structure
```typescript
interface Opportunity {
  title: string
  company: string
  type: 'job' | 'internship' | 'freelance' | 'grant' | 'program'
  location: string  // "Yaoundé, CM" | "Remote" | "Remote (Africa)"
  deadline?: Date
  salary_range_xaf?: [number, number]
  skills_required: string[]
  apply_url: string
  arm: string[]  // which arms are relevant
  verified: boolean  // verified by CodersHub team
}
```
## Employer Partnership Program
- Free posting for companies that hire 2+ CodersHub graduates
- Featured listing for sponsors (XAF 50,000/month)
- Graduate résumé database access for hiring partners
- "CodersHub Certified" badge on graduates' profiles

## Graduate Placement Tracking
- When a member gets hired → update `profiles.employment_status`
- Track: company, role, salary range, date
- Report placement rate monthly to CEO
- Success metric: ≥40% of DevCore graduates employed within 6 months
