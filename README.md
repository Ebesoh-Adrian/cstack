# CodersHub Innovations — Claude Skills System
## Complete Guide: How to Use Claude as Your Company OS

> **One AI. Every role. Every arm. Your entire company.**

---

## What Is This?

This is the **CodersHub Claude Skills System** — a collection of 51 specialized
skill files that transform Claude into a context-aware AI assistant that thinks,
speaks, and operates like a CodersHub team member.

Instead of explaining your entire company every time you open Claude, you load
the relevant skill and Claude already knows:

- Your company's DNA, mission, and values
- The exact arm or role you're working in
- The tech stack, conventions, and architecture
- Africa-first constraints that apply to every decision
- Who to escalate to, what tools to use, and how things work

---

## The Skill Library At a Glance

```
codershub-skills/
│
├── 🧠 MASTER SKILL
│   └── SKILL.md                          ← The company brain (read this first)
│
├── 👤 ROLE SKILLS (6 skills)
│   ├── roles/ceo.md                      ← CEO / Founder
│   ├── roles/coo.md                      ← Chief Operating Officer
│   ├── roles/cto.md                      ← CTO / Tech Lead
│   ├── roles/cmo.md                      ← Chief Marketing Officer
│   ├── roles/senior-designer.md          ← Senior Designer / DesignHub Lead
│   ├── roles/hr.md                       ← HR / People Operations
│   └── roles/arm-lead.md                 ← Any Arm Lead (DevCore/Labs/etc.)
│
├── 🏗️ ARM SKILLS (6 skills)
│   ├── arms/devcore.md                   ← Bootcamp management
│   ├── arms/labs.md                      ← Startup incubation
│   ├── arms/hubconnect.md                ← Community platform
│   ├── arms/designhub.md                 ← Design services
│   ├── arms/techspire.md                 ← Research arm
│   └── arms/opsdesk.md                   ← Internal operations
│
├── ⚙️ TECH SKILLS (11 skills)
│   ├── tech/database-schema.md           ← Supabase schema & migrations
│   ├── tech/auth-roles.md                ← Auth, roles, JWT, RLS
│   ├── tech/payments-integration.md      ← MoMo, Stripe, PayPal
│   ├── tech/notifications-system.md      ← WhatsApp, email, Slack, Discord
│   ├── tech/api-routes.md                ← Hono.js API layer
│   ├── tech/frontend-components.md       ← Next.js, React, Tailwind
│   ├── tech/cicd-deployment.md           ← GitHub Actions + Vercel
│   ├── tech/testing.md                   ← Vitest, Playwright
│   ├── tech/i18n.md                      ← English + French
│   ├── tech/monorepo-setup.md            ← Turborepo + pnpm
│   ├── tech/supabase-edge-functions.md   ← Cron jobs + automation
│   ├── tech/security.md                  ← Security & privacy
│   └── tech/performance.md              ← Lighthouse, Africa optimization
│
├── 🚀 PRODUCT SKILLS (5 skills)
│   ├── product/feature-spec.md           ← Writing feature specs / PRDs
│   ├── product/roadmap-planning.md       ← Prioritization, roadmaps
│   ├── product/member-portal.md          ← Portal UX & features
│   ├── product/website.md                ← Marketing site
│   ├── product/job-board.md              ← Talent & opportunities
│   └── product/mobile-app-strategy.md   ← PWA + React Native strategy
│
├── 📈 GROWTH SKILLS (6 skills)
│   ├── growth/marketing-campaigns.md     ← Campaign planning
│   ├── growth/seo.md                     ← SEO strategy
│   ├── growth/community-management.md   ← Community health & growth
│   ├── growth/content-strategy.md        ← Content creation & brand voice
│   ├── growth/email-marketing.md         ← Resend, newsletters, sequences
│   └── growth/partnerships.md            ← University, corporate, sponsors
│
├── 📊 OPS SKILLS (7 skills)
│   ├── ops/crm.md                        ← Lead management
│   ├── ops/analytics.md                  ← Metrics, PostHog, dashboards
│   ├── ops/incident-response.md          ← Production incidents
│   ├── ops/github-setup.md               ← Repo, teams, branch protection
│   ├── ops/whatsapp-integration.md       ← WhatsApp Cloud API
│   ├── ops/slack-discord-setup.md        ← Workspace & channel structure
│   └── ops/mentorship-program.md         ← Mentor-mentee system
│
├── 💰 FINANCE SKILLS (2 skills)
│   ├── finance/revenue-tracking.md       ← Revenue streams & reporting
│   └── finance/grants-fundraising.md     ← Grants, investors, pitch decks
│
└── 👥 HR-OPS SKILLS (2 skills)
    ├── hr-ops/onboarding.md              ← New hire & member onboarding
    ├── hr-ops/intern-program.md          ← Intern pipeline
    └── ops/legal-contracts.md            ← Contracts, IP, compliance
```

---

## How to Use These Skills in Claude

### Method 1: Claude.ai (Web or App) — Recommended

**Step 1: Open a new conversation in Claude.ai**

**Step 2: Upload the relevant skill file(s)**

Drag and drop the `.md` file(s) into the chat, then write your request.

**Examples:**

```
[Upload: SKILL.md + tech/payments-integration.md]
"Write the MoMo payment provider class for our payments package"
```

```
[Upload: SKILL.md + roles/ceo.md]
"Draft a monthly investor update memo for March 2025"
```

```
[Upload: SKILL.md + arms/devcore.md]
"Design the database migration for tracking cohort attendance"
```

**Step 3: Claude responds with full CodersHub context**

Claude knows your stack, constraints, naming conventions, Africa-first rules,
and role-specific responsibilities — without you having to explain anything.

---

### Method 2: Claude Code (Recommended for Developers)

Claude Code is a command-line tool that gives Claude persistent access to your
entire repo. Install it and run it inside the `company-os` folder.

**Setup:**
```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Navigate to your repo
cd /path/to/company-os

# Start Claude Code
claude
```

**With Claude Code, the skills live IN your repo:**
```
company-os/
├── .claude/
│   └── CLAUDE.md          ← Point to your skills here
├── skills/                ← Copy all skill files here
│   ├── SKILL.md
│   ├── roles/
│   ├── tech/
│   └── ...
└── ...
```

**Your `.claude/CLAUDE.md` should say:**
```markdown
# Claude Code Instructions for CodersHub company-os

Always read skills/SKILL.md first. It is the master context for this repo.

For role-specific tasks, also read:
- skills/roles/ for CEO/COO/CTO/CMO/HR/Designer/Arm Lead contexts
- skills/arms/ for arm-specific rules and data models
- skills/tech/ for implementation patterns
- skills/product/ for feature and UX decisions
- skills/growth/ for marketing and community work
- skills/ops/ for operational workflows
- skills/finance/ for financial matters
- skills/hr-ops/ for people operations
```

**Then use Claude Code naturally:**
```bash
# Claude Code will read the relevant skills automatically
> "Add a WhatsApp notification when a student submits an assignment"
> "Write the Supabase migration for the new events table"
> "Draft a job description for a HubConnect community manager"
> "Plan the Q3 roadmap for DevCore"
```

---

### Method 3: Claude Projects (Best for Teams)

Claude Projects let you save skills as persistent context — every team member
can open the project and Claude already has full company context.

**Setup:**

1. Go to Claude.ai → click "Projects" in the sidebar
2. Create a new project: "CodersHub Company OS"
3. In the project, go to "Project Instructions" and paste the master SKILL.md
4. Upload all sub-skill files to the project knowledge base

**Create separate projects per role/arm:**

| Project Name | Upload These Skills |
|---|---|
| "CodersHub — CEO Dashboard" | SKILL.md + roles/ceo.md + finance/* |
| "CodersHub — DevCore Arm" | SKILL.md + arms/devcore.md + tech/* |
| "CodersHub — Marketing" | SKILL.md + roles/cmo.md + growth/* |
| "CodersHub — Engineering" | SKILL.md + tech/* + product/* |
| "CodersHub — DesignHub" | SKILL.md + roles/senior-designer.md + arms/designhub.md |
| "CodersHub — HR & Ops" | SKILL.md + roles/hr.md + hr-ops/* + ops/* |
| "CodersHub — Labs" | SKILL.md + arms/labs.md + finance/* |
| "CodersHub — HubConnect" | SKILL.md + arms/hubconnect.md + growth/* |

---

## Recommended Skill Combinations

### For Developers
```
Always: SKILL.md
+ Pick the arm you're working on: arms/<arm>.md
+ Pick tech area: tech/<area>.md

Examples:
• "I'm adding payments to DevCore"
  → SKILL.md + arms/devcore.md + tech/payments-integration.md

• "I'm building the WhatsApp notification system"
  → SKILL.md + tech/notifications-system.md + tech/supabase-edge-functions.md

• "I'm setting up the monorepo for the first time"
  → SKILL.md + tech/monorepo-setup.md + tech/cicd-deployment.md
```

### For the CEO
```
SKILL.md + roles/ceo.md
+ add growth/partnerships.md when discussing deals
+ add finance/grants-fundraising.md when fundraising
+ add finance/revenue-tracking.md for financial reviews
```

### For the COO
```
SKILL.md + roles/coo.md + ops/analytics.md
+ add ops/incident-response.md when something breaks
+ add hr-ops/onboarding.md when hiring
```

### For the CMO
```
SKILL.md + roles/cmo.md
+ add growth/marketing-campaigns.md for campaign planning
+ add growth/content-strategy.md for content creation
+ add growth/email-marketing.md for email campaigns
+ add growth/seo.md for SEO work
```

### For Arm Leads
```
SKILL.md + roles/arm-lead.md + arms/<your-arm>.md
+ add product/feature-spec.md when speccing features
+ add product/roadmap-planning.md for planning cycles
```

### For the Senior Designer
```
SKILL.md + roles/senior-designer.md + arms/designhub.md
+ add product/website.md when designing web pages
+ add tech/frontend-components.md when collaborating with devs
```

### For HR
```
SKILL.md + roles/hr.md + hr-ops/onboarding.md + hr-ops/intern-program.md
+ add ops/legal-contracts.md for contract matters
```

---

## Prompting Best Practices

### ✅ Good prompts (context-aware)

```
"Using our DevCore curriculum structure, write the module spec for
a 'Next.js App Router' module including assignment criteria"

"As the CMO, draft a WhatsApp broadcast announcing cohort #3 enrollment is open.
Keep it under 160 chars and follow our brand voice rules."

"Write the Supabase RLS policies for the new `publications` table
in TechSpire, following our standard RLS template."

"I'm the DevCore arm lead. Help me plan the Q2 2025 roadmap using
the RICE prioritization framework we use."
```

### ❌ Weak prompts (no context)
```
"Write a notification"     ← Which channel? Which event? What format?
"Plan the roadmap"         ← For which arm? Which quarter? Which framework?
"Set up payments"          ← MoMo? Stripe? Which app? What flow?
```

### 💡 The Pattern That Works Best
```
"I am the [ROLE]. I am working on [ARM/MODULE].
The task is: [SPECIFIC TASK].
Constraints: [anything from the skill file worth reinforcing]"
```

---

## Keeping Skills Updated

Skills are **living documents**. Update them when:

| Change | Which skill to update |
|---|---|
| New arm added | SKILL.md + new `arms/<arm>.md` |
| Stack change | tech/*.md (relevant files) |
| New pricing | finance/revenue-tracking.md + arms/designhub.md |
| New team role | roles/<role>.md or roles/arm-lead.md |
| New integration | ops/<integration>.md |
| New payment gateway | tech/payments-integration.md |
| OKR change | roles/ceo.md + roles/arm-lead.md |
| New country launch | SKILL.md + growth/* |

**Who updates skills:**
- `SKILL.md` — CEO + CTO approval required
- `roles/*.md` — that role-holder + COO
- `arms/*.md` — arm lead + CTO
- `tech/*.md` — CTO
- `growth/*.md` — CMO
- `ops/*.md` — COO
- `finance/*.md` — CEO + COO

---

## Repo File Structure for Skills

Put your skills inside the company repo so everyone on the team has them:

```
company-os/
├── .claude/
│   └── CLAUDE.md          ← Claude Code instructions
├── skills/
│   ├── SKILL.md            ← Master skill (always loaded)
│   ├── roles/
│   ├── arms/
│   ├── tech/
│   ├── product/
│   ├── growth/
│   ├── ops/
│   ├── finance/
│   └── hr-ops/
└── ... (rest of codebase)
```

Add `skills/` to your `.gitignore`? **No.** These skills are company IP and
should be version-controlled. Access is limited by your GitHub team permissions.

---

## Quick Reference Card

Print this or pin it in your Slack workspace:

```
┌─────────────────────────────────────────────────────────┐
│         CODERSHUB CLAUDE SKILLS — QUICK REF             │
├─────────────────────────────────────────────────────────┤
│ ALWAYS LOAD: skills/SKILL.md                            │
├─────────────────────────────────────────────────────────┤
│ I am the CEO         → + roles/ceo.md                   │
│ I am the COO         → + roles/coo.md                   │
│ I am the CTO         → + roles/cto.md                   │
│ I am the CMO         → + roles/cmo.md                   │
│ I am the Designer    → + roles/senior-designer.md       │
│ I am HR              → + roles/hr.md                    │
│ I am an Arm Lead     → + roles/arm-lead.md              │
├─────────────────────────────────────────────────────────┤
│ Working on DevCore   → + arms/devcore.md                │
│ Working on Labs      → + arms/labs.md                   │
│ Working on HubConnect→ + arms/hubconnect.md             │
│ Working on DesignHub → + arms/designhub.md              │
│ Working on TechSpire → + arms/techspire.md              │
│ Working on OpsDesk   → + arms/opsdesk.md                │
├─────────────────────────────────────────────────────────┤
│ Database work        → + tech/database-schema.md        │
│ Auth/roles           → + tech/auth-roles.md             │
│ Payments             → + tech/payments-integration.md   │
│ Notifications        → + tech/notifications-system.md   │
│ API routes           → + tech/api-routes.md             │
│ Frontend/UI          → + tech/frontend-components.md    │
│ Deploy/CI            → + tech/cicd-deployment.md        │
│ WhatsApp             → + ops/whatsapp-integration.md    │
│ Marketing campaign   → + growth/marketing-campaigns.md  │
│ Content/copy         → + growth/content-strategy.md     │
│ SEO                  → + growth/seo.md                  │
│ Fundraising          → + finance/grants-fundraising.md  │
└─────────────────────────────────────────────────────────┘
```

---

## Frequently Asked Questions

**Q: Do I need to upload ALL skills every time?**
A: No. Always upload `SKILL.md` (master). Then add 1–2 specific sub-skills
relevant to your task. More skills = more context = better responses, but
3–4 files is usually the sweet spot.

**Q: Can multiple team members use the same Claude Project?**
A: Yes! With Claude Teams plan, you can share projects. The arm lead sets up
the project once, and all arm members use it.

**Q: What if Claude gives wrong code or outdated info?**
A: Update the relevant skill file. Skills are the source of truth — if Claude
is wrong, the skill is wrong. Fix the skill, and all future responses improve.

**Q: Can I use these with the Claude API?**
A: Yes. Load skill content as system prompt or as user context. For the API,
use the master SKILL.md as system prompt and append specific sub-skills to
the user message as `<context>` tags.

```typescript
const response = await anthropic.messages.create({
  model: "claude-sonnet-4-20250514",
  system: masterSkillContent,  // SKILL.md
  messages: [{
    role: "user",
    content: `<context>${devCoreSkillContent}</context>\n\nYour task here`
  }]
})
```

**Q: What's the difference between a role skill and an arm skill?**
A: Role skills define how you *think* and *decide* (CEO mindset, CMO strategy).
Arm skills define what you're *building* and *operating* (DevCore features,
Labs workflows). Use both when you're an arm lead.

**Q: Should interns get all the skills?**
A: Give interns: SKILL.md + their arm skill + relevant tech skills.
Withhold: finance skills, legal skills, CEO/COO/CTO role skills.

---

*Built for CodersHub Innovations — Yaoundé, Cameroon 🇨🇲*
*"We Stand for Builders"*
