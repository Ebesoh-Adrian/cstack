# Claude Code — CodersHub Innovations Company OS

> This file is read automatically by Claude Code when you run `claude` inside
> the `company-os` repo. It gives Claude full company context so you never
> have to explain anything from scratch.

---

## Always Read First

Before doing anything, read:
```
skills/SKILL.md
```
This is the master context file for the entire CodersHub ecosystem.

---

## Task → Skill Routing

When given a task, Claude Code should identify the relevant skill files and
read them before responding. Here is the routing map:

### By Role (who is asking)
| You are... | Read |
|---|---|
| CEO / Founder | skills/roles/ceo.md |
| COO | skills/roles/coo.md |
| CTO / Tech Lead | skills/roles/cto.md |
| CMO | skills/roles/cmo.md |
| Senior Designer | skills/roles/senior-designer.md |
| HR / People Ops | skills/roles/hr.md |
| DevCore Lead | skills/roles/arm-lead.md + skills/arms/devcore.md |
| Labs Lead | skills/roles/arm-lead.md + skills/arms/labs.md |
| HubConnect Lead | skills/roles/arm-lead.md + skills/arms/hubconnect.md |
| DesignHub Lead | skills/roles/arm-lead.md + skills/arms/designhub.md |
| TechSpire Lead | skills/roles/arm-lead.md + skills/arms/techspire.md |
| Mentor | skills/roles/mentor.md |
| Content Creator | skills/roles/content-creator.md |
| Intern / Developer | skills/SKILL.md + relevant tech/ skill |

### By Task Type
| Task | Read |
|---|---|
| Write a migration | skills/tech/database-schema.md |
| Auth / login / roles | skills/tech/auth-roles.md |
| Payment feature | skills/tech/payments-integration.md |
| WhatsApp / notification | skills/tech/notifications-system.md + skills/ops/whatsapp-integration.md |
| API route | skills/tech/api-routes.md |
| UI component / page | skills/tech/frontend-components.md |
| Deploy / CI | skills/tech/cicd-deployment.md |
| Edge function / cron | skills/tech/supabase-edge-functions.md |
| Write tests | skills/tech/testing.md |
| File upload | skills/tech/storage-files.md |
| i18n / translation | skills/tech/i18n.md |
| Monorepo / turbo | skills/tech/monorepo-setup.md |
| Security / RLS | skills/tech/security.md |
| Performance | skills/tech/performance.md |
| Feature spec / PRD | skills/product/feature-spec.md |
| Roadmap / priorities | skills/product/roadmap-planning.md |
| Portal features | skills/product/member-portal.md |
| Website / landing page | skills/product/website.md |
| Job board | skills/product/job-board.md |
| Mobile / PWA | skills/product/mobile-app-strategy.md |
| Marketing campaign | skills/growth/marketing-campaigns.md |
| Content / copy | skills/growth/content-strategy.md |
| SEO | skills/growth/seo.md |
| Email marketing | skills/growth/email-marketing.md |
| Partnerships | skills/growth/partnerships.md |
| Referral program | skills/growth/referral-program.md |
| Community management | skills/growth/community-management.md |
| CRM / leads | skills/ops/crm.md |
| Analytics / metrics | skills/ops/analytics.md |
| Incident / outage | skills/ops/incident-response.md |
| GitHub / repo setup | skills/ops/github-setup.md |
| Slack / Discord | skills/ops/slack-discord-setup.md |
| Mentorship program | skills/ops/mentorship-program.md |
| Event planning | skills/ops/event-management.md |
| Legal / contracts | skills/ops/legal-contracts.md |
| Hiring / HR | skills/roles/hr.md + skills/hr-ops/onboarding.md |
| Intern program | skills/hr-ops/intern-program.md |
| Performance review | skills/hr-ops/performance-review.md |
| Revenue / finance | skills/finance/revenue-tracking.md |
| Budget | skills/finance/budgeting.md |
| Fundraising / grants | skills/finance/grants-fundraising.md |

---

## Non-Negotiable Rules (Always Apply)

These rules override everything else and apply to every task:

1. **Africa-First** — Every feature must work on 3G mobile in Cameroon
2. **Bilingual** — Every user-facing string needs EN + FR versions
3. **MoMo Default** — Payment UI always shows MTN/Orange MoMo first
4. **RLS Always On** — Every new Supabase table must have RLS enabled
5. **XAF Base Currency** — All pricing displays in XAF first, USD in parentheses
6. **No Secrets in Code** — Environment variables only, never hardcoded
7. **TypeScript Strict** — No `any` types, strict mode always on

---

## Repo Structure Reminder

```
company-os/
├── apps/          (web, portal, admin, devcore, labs, hubconnect, designhub, techspire, api)
├── packages/      (ui, db, auth, payments, i18n, notifications, config, utils)
├── supabase/      (migrations, seed.sql, functions/)
├── skills/        (all skill files — YOU ARE HERE)
├── docs/          (architecture, runbooks, templates)
└── scripts/       (setup, seed, deploy)
```

---

## How to Add a New Skill

1. Create `skills/<category>/<skill-name>.md`
2. Add YAML frontmatter: `name`, `description` (be specific about triggers)
3. Add it to the routing table above
4. Announce in `#engineering` Slack channel

---

## Common Commands

```bash
pnpm dev                          # Start all apps
pnpm dev --filter=<arm>           # Start one app
pnpm db:migrate                   # Run migrations
pnpm db:types                     # Regenerate TS types
pnpm lint && pnpm typecheck       # Code quality
pnpm test                         # Run all tests
pnpm i18n:check                   # Verify EN + FR parity
```

---

*Last updated: 2025 | CodersHub Innovations — Yaoundé, Cameroon 🇨🇲*
