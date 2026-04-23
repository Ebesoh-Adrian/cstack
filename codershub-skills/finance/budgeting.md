---
name: codershub-budgeting
description: >
  Sub-skill for budget planning and financial management at CodersHub. Use when
  allocating arm budgets, reviewing monthly spend, planning for a new quarter,
  managing expenses, or handling financial controls. Trigger on: "budget",
  "budget planning", "expense", "spend", "financial controls", "arm budget",
  "quarterly budget", "cost management", "burn rate", "financial plan".
---
# Budgeting Sub-Skill

## Annual Budget Framework
Total budget is set by CEO + COO based on projected revenue.
Each arm receives a quarterly budget allocation.

## Budget Categories
```
PEOPLE (45% of total)
  ├── Full-time salaries
  ├── Intern stipends
  └── Contractor/freelance

MARKETING (20%)
  ├── Paid social ads (Meta/Instagram)
  ├── Content creation (video, design)
  ├── Events & activations
  └── Tools (email, analytics)

INFRASTRUCTURE (10%)
  ├── Supabase (Pro plan: ~$25/month)
  ├── Vercel (Pro plan: ~$20/app/month × 8 apps)
  ├── Resend (email)
  ├── GitHub Teams
  ├── PostHog, Sentry
  └── Other SaaS tools

EVENTS (10%)
  ├── Venue rental
  ├── A/V equipment
  ├── Catering
  └── Speaker travel

LEARNING & DEVELOPMENT (5%)
  ├── Courses for team members
  ├── Conference tickets
  └── Books/resources

RESERVE (10%)
  └── Emergency, unexpected costs, opportunity fund
```

## Arm Budget Request Process
1. Arm lead fills `docs/templates/budget-request.md`
2. Submitted to COO by 25th of each month for next month
3. COO reviews + approves up to XAF 500K
4. CEO sign-off required above XAF 500K
5. Approved budget logged in OpsDesk

## Expense Rules
- All expenses >XAF 10,000 need receipt + OpsDesk task documenting purpose
- No personal expenses charged to company without pre-approval
- Software subscriptions: COO must approve all new recurring tools
- Cash payments: max XAF 50,000 per transaction, always receipted

## Monthly Budget Review (COO runs this)
```
Actual spend vs budget per category
Variance analysis: over/under by >10% = flag and explain
Projection: will we hit end-of-month within budget?
Action items: reallocate if needed
```

## Cost-Saving Targets (Africa-specific)
- Use free tiers aggressively early (Supabase free = 500MB, Vercel hobby = free)
- Prefer annual billing for SaaS (20–40% savings)
- Negotiate with Meta for NGO/education discounts on ad spend
- Supabase has startup program — apply for credits
- Vercel has startup/OSS program — apply early
