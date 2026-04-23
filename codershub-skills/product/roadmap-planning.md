---
name: codershub-roadmap
description: >
  Sub-skill for product roadmap planning at CodersHub. Use when prioritizing
  features, planning quarterly roadmaps, writing the product vision, or
  deciding what to build next. Trigger on: "roadmap", "what to build next",
  "prioritization", "quarterly plan", "product vision", "backlog grooming",
  "feature priority", "sprint planning".
---
# Roadmap Planning Sub-Skill
## Prioritization Framework (RICE)
```
Score = (Reach × Impact × Confidence) / Effort

Reach:      How many users affected per month? (1–10 scale)
Impact:     How much does it move a key metric? (0.25/0.5/1/2/3)
Confidence: How sure are we? (100%/80%/50%)
Effort:     Person-weeks to build (1–10)
```
## Roadmap Horizons
- **Now** (current sprint): committed, fully specced
- **Next** (next 1–2 sprints): specced, prioritized
- **Later** (this quarter): identified, rough sizing
- **Future** (next quarter+): ideas, not committed

## Quarterly Planning Process
1. Each arm lead submits top 5 feature requests + RICE scores
2. COO + CEO review: align with OKRs
3. Final roadmap published to `#product-roadmap` Slack channel
4. Arm leads assign to developers in OpsDesk

## Non-Negotiable "Always On" Items
These are never removed from the roadmap:
- i18n completeness (FR parity)
- Mobile performance (Lighthouse ≥90)
- Accessibility (WCAG AA)
- Africa-first design principle compliance

## Feature Request Sources
1. User feedback (portal feedback widget)
2. CRM: common themes in lead inquiries
3. HubConnect: community posts + requests
4. Arm lead weekly sync
5. CEO/COO strategic direction
