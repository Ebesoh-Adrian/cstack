---
name: codershub-onboarding
description: >
  Sub-skill for onboarding new team members, interns, and members at
  CodersHub. Use when setting up access, writing welcome messages, assigning
  mentors, or running the 2-week onboarding program. Trigger on: "onboarding",
  "new hire", "new intern", "new team member", "welcome", "first day",
  "access setup", "new member", "onboard".
---
# Onboarding Sub-Skill
## Access Provisioning Checklist
```
GitHub:    invite to codershublabs org → assign team (arm)
Supabase:  create profile → assign role → verify RLS access
Slack:     invite → add to #general, #all-hands, #arm-channel
Discord:   invite link → assign role (team/mentor/intern)
WhatsApp:  add to team group + arm group
Vercel:    add to team (read only for non-devs, full for devs)
```
## Welcome Message Template (WhatsApp)
```
Hey [Name]! 👋 Welcome to CodersHub Innovations!

You're now part of a team building Africa's most disciplined tech ecosystem.

Your first steps:
1. Read our company guide: [link to SKILL.md/docs]
2. Set up your dev environment (if technical): [link to setup guide]
3. Intro call with [Arm Lead] scheduled for [date/time]

We're glad you're here. Let's build 🚀
– The CodersHub Team
```
## 30-60-90 Day Plan
**30 days**: Learn the ecosystem, complete first task, meet the team
**60 days**: Own a feature/project end-to-end
**90 days**: Mentor someone newer, contribute to arm KPIs

## Member Onboarding (Community Members)
- Triggered on first login to portal
- Welcome email (EN or FR based on browser locale)
- Guided tour of portal features
- Prompt to join HubConnect + Discord
- Suggested first actions: complete profile, join a cohort waitlist, RSVP to next event
