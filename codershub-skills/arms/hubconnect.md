---
name: codershub-hubconnect
description: >
  Sub-skill for HubConnect — CodersHub's community and networking platform.
  Use when building community features, event management, mentorship matching,
  discussion posts, job board, member profiles, or Discord/Slack community
  integration. Trigger on: "HubConnect", "community", "event", "mentorship",
  "networking", "discussion", "job board", "member profile", "community post".
---
# HubConnect Arm Sub-Skill
## Community Features
- **Posts**: text, code snippet, project showcase, question
- **Events**: in-person (Yaoundé + other cities), virtual (stream_url), hybrid
- **Mentorship**: request → match → schedule → session → review
- **Job Board**: opportunities from partner companies + community referrals
- **Member Directory**: searchable by skills, arm, city, availability

## Post Types & Moderation
```typescript
type PostType = 'update' | 'question' | 'showcase' | 'opportunity' | 'event'
// Moderation: arm_admin can hide/delete. Auto-flag on profanity.
// Featured posts: pinned by arm_admin to top of feed
```
## Mentorship Matching Algorithm
1. Student requests mentorship with topic tags
2. System matches mentors with overlapping skills + availability
3. Top 3 matches presented to student
4. Student picks → mentor notified via WhatsApp
5. Session scheduled → calendar invite + reminder

## Event Types
- **Tech Talk**: 1-hour presentation, virtual or hybrid
- **Hackathon**: 24–48hr, team-based, themed
- **Networking Mixer**: informal, in-person, Yaoundé
- **Workshop**: hands-on, 3–6 hours, DevCore or community-led

## Discord Integration
- `#general` → synced with HubConnect feed (announcements only)
- `#projects` → showcase posts auto-posted
- `#jobs` → job board auto-post
- New member on HubConnect → auto-invited to Discord server

## WhatsApp Broadcast Lists
- "CodersHub Community" (all members)
- "DevCore Students" (active cohort only)
- "Founders Network" (Labs participants)
