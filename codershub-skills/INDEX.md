# CodersHub Skills — Master Index
> 60 skill files that power Claude as your company OS.
> Always load `SKILL.md` first, then add the specific skills for your task.

---

## 🧠 Foundation
| File | What It Does |
|---|---|
| `SKILL.md` | **ALWAYS LOAD THIS** — Company DNA, architecture, all arms, DB schema, env vars, Africa-first rules |
| `CLAUDE.md` | Goes in `.claude/CLAUDE.md` in the repo — routes Claude Code to correct skills automatically |
| `HOW-TO-USE-CLAUDE.md` | Full guide for every team member on how to use Claude with these skills |

---

## 👤 Role Skills — Who You Are
| File | Who It's For |
|---|---|
| `roles/ceo.md` | CEO / Founder — strategy, vision, investors, OKRs, key decisions |
| `roles/coo.md` | COO — operations, process, KPIs, cross-arm coordination |
| `roles/cto.md` | CTO / Tech Lead — architecture, engineering standards, tech decisions |
| `roles/cmo.md` | CMO — brand, marketing, campaigns, social media, growth |
| `roles/senior-designer.md` | Senior Designer / DesignHub Lead — design system, UX, DesignHub clients |
| `roles/hr.md` | HR / People Ops — hiring, contracts, culture, compensation |
| `roles/arm-lead.md` | Any Arm Lead — program management, team, KPIs, roadmap |
| `roles/mentor.md` | Mentors — session structure, grading, feedback, ethics |
| `roles/content-creator.md` | Content Creator / Social Manager — posts, calendar, brand voice |

---

## 🏗️ Arm Skills — Where You Work
| File | What It Covers |
|---|---|
| `arms/devcore.md` | Bootcamp cohorts, curriculum, enrollment, grading, certificates, HIBES |
| `arms/labs.md` | Startup incubation, application pipeline, milestones, Demo Day |
| `arms/hubconnect.md` | Community posts, events, mentorship, job board, Discord/WhatsApp |
| `arms/designhub.md` | Client design projects, service packages, pricing, delivery workflow |
| `arms/techspire.md` | Research publications, peer review, workshops, TechSpire Summit |
| `arms/opsdesk.md` | Internal tasks, SOPs, documents, automations, team ops |

---

## ⚙️ Tech Skills — How You Build
| File | What It Covers |
|---|---|
| `tech/database-schema.md` | Supabase migrations, RLS policies, naming conventions, type generation |
| `tech/auth-roles.md` | Supabase Auth, JWT claims, role hierarchy, route protection |
| `tech/payments-integration.md` | MoMo (CinetPay), Stripe, PayPal, XAF/USD conversion, webhooks |
| `tech/notifications-system.md` | WhatsApp, email (Resend), Slack, Discord, in-app notifications |
| `tech/api-routes.md` | Hono.js API layer, route structure, middleware, response format |
| `tech/frontend-components.md` | Next.js, React, Tailwind, design system in code, i18n in components |
| `tech/cicd-deployment.md` | GitHub Actions, Vercel deployment, env vars, rollback |
| `tech/testing.md` | Vitest, React Testing Library, Playwright, coverage targets |
| `tech/i18n.md` | English + French, next-intl, translation keys, French-specific rules |
| `tech/monorepo-setup.md` | Turborepo, pnpm workspaces, adding new apps, shared packages |
| `tech/supabase-edge-functions.md` | Cron jobs, webhook handlers, scheduled automations |
| `tech/storage-files.md` | Supabase Storage buckets, upload patterns, file validation, signed URLs |
| `tech/security.md` | RLS, input validation, secret rotation, data privacy, Cameroon context |
| `tech/performance.md` | Lighthouse targets, Core Web Vitals, Africa mobile optimization |

---

## 🚀 Product Skills — What You Build
| File | What It Covers |
|---|---|
| `product/feature-spec.md` | Writing feature specs, user stories, acceptance criteria, sizing |
| `product/roadmap-planning.md` | RICE prioritization, quarterly planning, backlog grooming |
| `product/member-portal.md` | Portal sections, URL structure, progress tracking, notification center |
| `product/website.md` | Marketing site pages, homepage sections, CTA hierarchy, performance |
| `product/job-board.md` | Opportunity types, employer partnerships, graduate placement tracking |
| `product/mobile-app-strategy.md` | PWA approach, React Native future plan, Africa mobile rules |

---

## 📈 Growth Skills — How You Grow
| File | What It Covers |
|---|---|
| `growth/marketing-campaigns.md` | Campaign briefs, cohort launch playbook, platform content formats |
| `growth/seo.md` | Target keywords (FR+EN), on-page checklist, technical SEO, blog strategy |
| `growth/community-management.md` | Health metrics, moderation, weekly rhythm, conflict resolution |
| `growth/content-strategy.md` | Content pillars, brand voice, blog template, content calendar |
| `growth/email-marketing.md` | Resend, email types, newsletter structure, list segmentation |
| `growth/partnerships.md` | Partner types, MOU template, outreach scripts, tracking |
| `growth/referral-program.md` | Referral codes, rewards, ambassador program, campus ambassadors |

---

## 📊 Ops Skills — How You Operate
| File | What It Covers |
|---|---|
| `ops/crm.md` | Lead sources, lifecycle, routing, follow-up sequences, automations |
| `ops/analytics.md` | PostHog events, Plausible, key dashboards, data-driven rules |
| `ops/incident-response.md` | Severity levels, response steps, rollback commands, monitoring |
| `ops/github-setup.md` | Org structure, CODEOWNERS, branch protection, required secrets |
| `ops/whatsapp-integration.md` | Meta Cloud API setup, message templates, broadcast lists, webhooks |
| `ops/slack-discord-setup.md` | Channel structure (Slack=team, Discord=community), webhook bots |
| `ops/mentorship-program.md` | Mentor profiles, matching algorithm, session structure, incentives |
| `ops/event-management.md` | Event types, planning timeline, livestream setup, sponsorship tiers |
| `ops/legal-contracts.md` | Required documents, IP policy, governing law, disclaimers |

---

## 💰 Finance Skills — How You Fund It
| File | What It Covers |
|---|---|
| `finance/revenue-tracking.md` | Revenue streams, key metrics (MRR/ARR/LTV), monthly report format |
| `finance/budgeting.md` | Budget categories, arm request process, expense rules, cost savings |
| `finance/grants-fundraising.md` | Grant sources, application components, investor memo, pitch deck outline |

---

## 👥 HR-Ops Skills — How You Build the Team
| File | What It Covers |
|---|---|
| `hr-ops/onboarding.md` | Access provisioning, welcome messages, 30-60-90 day plan |
| `hr-ops/intern-program.md` | Eligibility, intern tracks, project structure, evaluation, conversion |
| `hr-ops/performance-review.md` | Review cadence, quarterly form, PIP process, promotion criteria |

---

## Quick Combos (Most Common Tasks)

```
🛠️  Build a feature end-to-end:
    SKILL.md + arms/<arm>.md + tech/database-schema.md + tech/api-routes.md
    + tech/frontend-components.md + product/feature-spec.md

💳  Add payments to any arm:
    SKILL.md + arms/<arm>.md + tech/payments-integration.md
    + tech/notifications-system.md

📣  Launch a cohort campaign:
    SKILL.md + roles/cmo.md + growth/marketing-campaigns.md
    + growth/email-marketing.md + growth/content-strategy.md

🔧  Fix a production incident:
    SKILL.md + ops/incident-response.md + tech/cicd-deployment.md

👋  Hire and onboard someone:
    SKILL.md + roles/hr.md + hr-ops/onboarding.md + roles/arm-lead.md

📊  Monthly company review:
    SKILL.md + roles/ceo.md + roles/coo.md + finance/revenue-tracking.md
    + ops/analytics.md

🌍  Plan international expansion:
    SKILL.md + roles/ceo.md + growth/partnerships.md
    + finance/grants-fundraising.md
```

---
*CodersHub Innovations — Yaoundé, Cameroon 🇨🇲 | "We Stand for Builders"*
