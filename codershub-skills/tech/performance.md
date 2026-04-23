---
name: codershub-performance
description: >
  Sub-skill for web performance optimization at CodersHub. Use when improving
  page load times, Lighthouse scores, Core Web Vitals, or optimizing for
  low-bandwidth African users. Trigger on: "performance", "slow page",
  "Lighthouse", "Core Web Vitals", "LCP", "CLS", "page speed", "optimize",
  "low bandwidth", "mobile performance".
---
# Performance Sub-Skill
## Performance Targets (All Apps)
| Metric | Target | Critical threshold |
|---|---|---|
| Lighthouse Performance | ≥90 | <70 is a blocker |
| LCP (Largest Contentful Paint) | <2.5s | <4s on 3G |
| CLS (Cumulative Layout Shift) | <0.1 | <0.25 |
| FID / INP | <100ms | <300ms |
| Bundle size (initial JS) | <150KB | <300KB |
| Image sizes | <100KB hero | <50KB thumbnails |

## Africa-Specific Performance Rules
1. Test on simulated 3G (Chrome DevTools → Network throttling)
2. Test on Android mid-range (Moto G series DevTools emulation)
3. All images: WebP format, lazy loaded, with explicit `width` and `height`
4. No web fonts loaded before LCP element
5. Service worker for caching static assets (PWA-light)

## Quick Wins Checklist
- [ ] `next/image` for all images
- [ ] `next/font` for Google Fonts (no external request)
- [ ] Dynamic import for heavy components (charts, modals)
- [ ] `loading="lazy"` on below-fold images
- [ ] Remove unused Tailwind classes (purge configured)
- [ ] Gzip/Brotli enabled on Vercel (automatic)

## Performance Monitoring
```bash
# Run Lighthouse locally
pnpm lighthouse http://localhost:3000
# Check bundle sizes
pnpm analyze --filter=web
```
