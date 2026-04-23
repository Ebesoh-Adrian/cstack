---
name: codershub-github-setup
description: >
  Sub-skill for setting up and managing the CodersHub GitHub organization and
  repositories. Use when configuring the repo, setting up teams, branch
  protection, CODEOWNERS, secrets, or GitHub Actions. Trigger on: "GitHub
  setup", "repo setup", "CODEOWNERS", "branch protection", "GitHub teams",
  "GitHub secrets", "Actions setup", "organization setup".
---
# GitHub Setup Sub-Skill
## Organization: `codershublabs`
## Teams Structure
```
codershublabs/
├── @codershublabs/core-team (CEO, COO, CTO — repo admins)
├── @codershublabs/devcore-team
├── @codershublabs/labs-team
├── @codershublabs/hubconnect-team
├── @codershublabs/designhub-team
├── @codershublabs/techspire-team
└── @codershublabs/interns (read-only)
```
## CODEOWNERS File
```
# .github/CODEOWNERS
/apps/devcore/         @codershublabs/devcore-team
/apps/labs/            @codershublabs/labs-team
/apps/hubconnect/      @codershublabs/hubconnect-team
/apps/designhub/       @codershublabs/designhub-team
/apps/techspire/       @codershublabs/techspire-team
/packages/             @codershublabs/core-team
/supabase/             @codershublabs/core-team
```
## Required GitHub Secrets
```
VERCEL_TOKEN, VERCEL_ORG_ID, VERCEL_PROJECT_ID_*
SUPABASE_ACCESS_TOKEN, SUPABASE_PROJECT_ID
SLACK_WEBHOOK_URL (for deploy notifications)
```
## Branch Strategy
- `main`: production (protected, no direct push)
- `develop`: staging
- `feature/<arm>/<description>`: feature branches
- PR required to merge to `main` or `develop`
