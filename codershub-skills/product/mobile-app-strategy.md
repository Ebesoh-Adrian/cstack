---
name: codershub-mobile
description: >
  Sub-skill for mobile strategy at CodersHub — PWA approach, React Native
  plans, mobile UX, and Africa mobile-first considerations. Trigger on:
  "mobile app", "PWA", "React Native", "mobile experience", "app store",
  "Android", "mobile-first", "offline mode", "mobile strategy".
---
# Mobile App Strategy Sub-Skill
## Current Approach: PWA-First
All Next.js apps are progressively enhanced to PWA:
- `manifest.json` with app name, icons, theme color
- Service worker for offline caching of key pages
- "Add to Home Screen" prompt for engaged users (after 3 visits)
- Push notifications via Web Push API

## Why PWA over Native (Current Phase)
- Faster to ship (same codebase as web)
- No app store approval needed
- Works on low-end Android devices (dominant in Cameroon)
- Auto-updates (no app store update friction)

## Future: React Native (Phase 2)
When to build native: when MAM > 2000 AND PWA engagement < 40%
Stack: React Native + Expo + Supabase (same DB, same API)
Priority screens for native:
1. Dashboard + notifications
2. Learning modules (offline-capable)
3. Community feed
4. Mentorship chat

## Africa Mobile Considerations
- Target: Android 8+ (covers 85%+ of Cameroon market)
- iOS secondary (lower market share in Central Africa)
- Offline first for DevCore learning modules
- WhatsApp deep links instead of in-app chat (lower development cost)
- Low-data mode: text-first UI, images optional/on-demand
