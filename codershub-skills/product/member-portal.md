---
name: codershub-portal
description: >
  Sub-skill for the Member Portal — the personal dashboard for all CodersHub
  students, members, and founders. Use when building portal features, the
  onboarding flow, profile management, enrollment tracking, or the opportunity
  board. Trigger on: "portal", "member dashboard", "student portal", "my
  courses", "my profile", "enrollment tracking", "opportunity board", "member
  experience".
---
# Member Portal Sub-Skill
## Portal Sections
| Section | Available to | Description |
|---|---|---|
| Dashboard | All members | Overview: progress, upcoming events, notifications |
| My Learning | Students (DevCore enrolled) | Modules, assignments, submissions, certificate |
| My Startup | Founders (Labs enrolled) | Incubation status, milestones, mentor info |
| Community | All members | HubConnect feed, events, member directory |
| Opportunities | All members | Jobs, internships, grants, scholarships |
| My Profile | All members | Edit profile, skills, portfolio, social links |
| Settings | All members | Language, notifications, payment history |

## Portal URL Structure
```
/[locale]/portal/dashboard
/[locale]/portal/learning
/[locale]/portal/startup
/[locale]/portal/community
/[locale]/portal/opportunities
/[locale]/portal/profile
/[locale]/portal/settings
```
## Notification Center
- Bell icon in navbar
- Grouped by type: learning, community, payments, system
- Mark as read / mark all as read
- Deep link to relevant section on click

## Progress Tracking (DevCore students)
```typescript
// Progress percentage = completed assignments / total assignments × 100
// Show: module progress bars, overall cohort progress, days until deadline
```
