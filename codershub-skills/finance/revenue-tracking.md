---
name: codershub-finance
description: >
  Sub-skill for financial tracking, revenue reporting, budget management, and
  financial planning at CodersHub. Trigger on: "revenue", "budget", "finance",
  "profit", "expenses", "financial report", "cash flow", "XAF", "monthly
  revenue", "cost", "pricing", "financial planning", "P&L".
---
# Finance Sub-Skill
## Revenue Streams
| Stream | Arm | Currency | Frequency |
|---|---|---|---|
| Bootcamp enrollment fees | DevCore | XAF | Per cohort |
| Monthly memberships | Portal/HubConnect | XAF/USD | Monthly |
| Yearly memberships | Portal | XAF/USD | Annual |
| Design services | DesignHub | XAF/USD | Per project |
| Incubation program fee | Labs | XAF | Per startup |
| Sponsorships | All | XAF/USD | Variable |
| Grants | All | USD/EUR | Variable |

## Key Financial Metrics
- MRR (Monthly Recurring Revenue) — subscriptions only
- ARR (Annual Recurring Revenue) — MRR × 12
- Gross Revenue — all income
- Net Revenue — gross minus refunds
- CAC (Customer Acquisition Cost) — marketing spend / new paying users
- LTV (Lifetime Value) — avg revenue per user × avg retention months

## Budget Allocation Template
```
Revenue: XAF [X]
├── People (salaries/stipends): 45%
├── Marketing: 20%
├── Infrastructure (Supabase, Vercel, tools): 10%
├── Events: 10%
├── R&D / New features: 10%
└── Reserve: 5%
```
## Monthly Financial Report Format
1. Total revenue (breakdown by arm + stream)
2. Top 3 revenue drivers
3. Expenses vs budget
4. MoMo vs Stripe vs PayPal split
5. Outstanding invoices (DesignHub clients)
6. Next month projection
