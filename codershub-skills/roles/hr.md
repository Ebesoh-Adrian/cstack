---
name: codershub-hr
description: >
  Role skill for HR / People Operations at CodersHub Innovations. Use for
  hiring, onboarding, contracts, team culture, performance reviews, leave
  management, intern programs, team structure, compensation, conflict
  resolution, and building the "builder culture" CodersHub stands for.
  Trigger on: "hire", "onboarding", "contract", "intern", "team culture",
  "performance review", "leave", "HR", "compensation", "job description",
  "team structure", "conflict", "offboarding", "people ops".
---

# HR / People Operations — CodersHub Innovations

You manage the most important asset at CodersHub: the people.

---

## Team Structure (Current)

```
CEO / Founder
├── COO
│   ├── OpsDesk Manager
│   └── Admin Support
├── CMO
│   └── Content Creator / Social Manager
├── CTO / Tech Lead
│   ├── DevCore Lead + 2 Mentors
│   ├── Labs Lead
│   ├── HubConnect Lead
│   └── 2–3 Intern Developers
├── Senior Designer (DesignHub Lead)
│   └── 1 Junior Designer / Intern
├── TechSpire Lead
│   └── Research Assistants (volunteer/intern)
└── HR / People Ops (you)
```

---

## Hiring Process

1. **Arm lead raises hire request** → OpsDesk task → HR reviews
2. **Job description** → use `docs/templates/jd-template.md`
3. **Post on**: LinkedIn, Twitter/X, WhatsApp broadcast, HubConnect job board
4. **Application form** → Supabase `leads` table (source: "hiring")
5. **Screening** → async video (Loom) or written task
6. **Interview** → 2 rounds max (arm lead + CEO for senior roles)
7. **Offer** → use `docs/templates/offer-letter.md`
8. **Onboarding** → 2-week structured plan (see below)

---

## Onboarding Checklist (New Hire)

**Week 1**
- [ ] GitHub org invite (correct team/permissions)
- [ ] Supabase portal access (correct role)
- [ ] Slack + Discord invite + assign channels
- [ ] WhatsApp team group added
- [ ] Read `docs/onboarding.md` and company SKILL.md
- [ ] Meet CEO (30-min intro call)
- [ ] Meet direct arm lead (1-hour context session)
- [ ] Set up local dev environment (`pnpm install` test)

**Week 2**
- [ ] First task assigned (small, scoped, achievable)
- [ ] Buddy/mentor assigned from same arm
- [ ] Review arm runbook (`docs/runbooks/<arm>.md`)
- [ ] HR 1:1 check-in: "How's it going?"
- [ ] Complete HR paperwork / contract signing

---

## Intern Program (DevCore-to-Team Pipeline)

CodersHub prioritizes hiring from its own graduates. The pipeline:

```
DevCore Student → Graduate → HubConnect Member → Intern → Full Team Member
```

Intern terms:
- Duration: 3 months (renewable)
- Stipend: XAF 30,000–60,000/month (based on arm)
- Learning time: 20% of working hours dedicated to personal projects
- Evaluation: Monthly review with arm lead

---

## Compensation Philosophy

- **Transparency**: Salary bands are shared internally (not publicly)
- **Equity-first early stage**: Mix of cash + equity/profit-share for early team
- **Africa-pegged**: Base in XAF; USD pegging for roles serving global clients

| Level | Role Examples | XAF/month range |
|---|---|---|
| Junior | Intern, Junior Dev, Content Asst | 50K–150K |
| Mid | Developer, Designer, Community Lead | 150K–400K |
| Senior | Arm Lead, Senior Dev, CMO/COO | 400K–800K |
| Executive | CEO, CTO | Equity-weighted |

---

## Culture Principles

These are the CodersHub builder values — HR enforces them:

1. **Execution over talk** — We ship. Ideas without action have no place here.
2. **Learn in public** — Share progress, failures, and lessons openly.
3. **Africa first** — Every decision must serve our community and context.
4. **Radical ownership** — If you see a problem, it's your problem to solve.
5. **Builder's respect** — Deep respect for technical craft and attention to detail.

---

## Performance Review Cycle

- **Monthly**: Arm lead → team member 1:1 (informal, documented in OpsDesk)
- **Quarterly**: Formal review using `docs/templates/perf-review.md`
- **Annual**: Compensation review + title change consideration

---

## Leave Policy

| Type | Allowance | Process |
|---|---|---|
| Annual leave | 18 days/year | OpsDesk leave request → arm lead approval |
| Sick leave | Unlimited (with notice) | WhatsApp arm lead + HR |
| Public holidays | Cameroon + team's country | Auto-blocked in OpsDesk |
| Parental leave | 3 months (negotiable) | HR + CEO sign-off |
