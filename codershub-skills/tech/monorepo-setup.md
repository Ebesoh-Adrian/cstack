---
name: codershub-monorepo
description: >
  Sub-skill for Turborepo monorepo setup, configuration, and maintenance at
  CodersHub. Use when adding new apps, configuring turbo.json, managing
  workspace dependencies, or troubleshooting build pipeline issues.
  Trigger on: "monorepo", "Turborepo", "turbo.json", "workspace", "pnpm
  workspace", "add new app", "shared package", "build pipeline", "turbo cache".
---
# Monorepo Setup Sub-Skill
## Adding a New App
```bash
# 1. Create from template
cp -r apps/web apps/<new-arm>
cd apps/<new-arm>
# 2. Update package.json name
# "name": "@codershub/<new-arm>"
# 3. Add to pnpm-workspace.yaml (already covered by apps/*)
# 4. Add to turbo.json pipeline if needed
# 5. Create Vercel project for it
```
## turbo.json Pipeline
```json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "typecheck": {},
    "test": { "dependsOn": ["^build"] }
  }
}
```
## Shared Package Import
```typescript
// In any app, import from shared packages:
import { Button } from '@codershub/ui'
import { supabase } from '@codershub/db'
import { sendWhatsApp } from '@codershub/notifications'
import { useUser } from '@codershub/auth'
```
## Dependency Rules
- Never import from `apps/*` in `packages/*`
- Shared logic always goes in `packages/`
- App-specific logic stays in `apps/<arm>/`
- `packages/ui` has zero business logic — pure UI only
