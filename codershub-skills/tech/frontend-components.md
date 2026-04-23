---
name: codershub-frontend
description: >
  Sub-skill for frontend development at CodersHub. Use when building React
  components, Next.js pages, Tailwind styling, the shared UI library, or
  implementing the design system in code. Trigger on: "component", "page",
  "Next.js", "React", "Tailwind", "UI library", "responsive", "layout",
  "dark mode", "frontend", "shadcn", "client component", "server component".
---
# Frontend Sub-Skill
## Component Location Rules
- Shared across arms → `packages/ui/src/components/`
- Arm-specific → `apps/<arm>/components/`
- Page layouts → `apps/<arm>/app/[locale]/layout.tsx`
## Server vs Client Components
- Default: **Server Component** (better performance)
- Use `'use client'` only for: state, events, browser APIs, animations
## Tailwind Config (extends design system)
```typescript
// packages/config/tailwind.ts
export const colors = {
  primary: '#00FF88', dark: '#0A0A0A',
  surface: '#111111', surface2: '#1A1A1A',
  border: '#2A2A2A', accent: '#00C4FF',
  warning: '#FFB800', error: '#FF4444'
}
```
## i18n in Components
```typescript
import { useTranslations } from 'next-intl'
export function EnrollButton() {
  const t = useTranslations('devcore')
  return <Button>{t('enroll_now')}</Button>
}
```
## Mobile-First Breakpoints
```
default (320px+) → sm (640px+) → md (768px+) → lg (1024px+) → xl (1280px+)
Always design default (mobile) first, then add md/lg overrides.
```
## Performance Rules
- Images: always use `next/image` with `sizes` prop
- Fonts: preload Space Grotesk + Inter in `layout.tsx`
- Code split: dynamic import for modals, drawers, heavy charts
