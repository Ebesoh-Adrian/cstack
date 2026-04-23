---
name: codershub-cicd
description: >
  Sub-skill for CI/CD and deployment at CodersHub. Use when setting up GitHub
  Actions workflows, configuring Vercel projects, managing environment
  variables, troubleshooting deployments, or setting up branch protection.
  Trigger on: "deploy", "CI/CD", "GitHub Actions", "Vercel", "workflow",
  "pipeline", "environment variables", "branch protection", "production deploy".
---
# CI/CD & Deployment Sub-Skill
## Vercel Projects Map
| App | Vercel Project | Domain |
|---|---|---|
| web | codershub-web | codershublabs.com |
| portal | codershub-portal | portal.codershublabs.com |
| admin | codershub-admin | admin.codershublabs.com |
| devcore | codershub-devcore | devcore.codershublabs.com |
| labs | codershub-labs | labs.codershublabs.com |
| hubconnect | codershub-hubconnect | hub.codershublabs.com |
| designhub | codershub-designhub | design.codershublabs.com |
| techspire | codershub-techspire | research.codershublabs.com |

## Deploy Command per App
```bash
vercel --prod --cwd apps/web
vercel --prod --cwd apps/portal
# etc.
```
## GitHub Actions: PR Check
```yaml
name: CI
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint && pnpm typecheck && pnpm test
```
## Env Var Management
- Development: `.env.local` (never commit)
- Production: Vercel Dashboard → Project → Environment Variables
- Secrets: GitHub Secrets (for Actions) + Vercel (for runtime)
## Rollback
```bash
vercel rollback [deployment-url] --scope codershublabs
```
