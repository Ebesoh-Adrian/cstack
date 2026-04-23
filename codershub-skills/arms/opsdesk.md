---
name: codershub-opsdesk
description: >
  Sub-skill for OpsDesk — CodersHub's internal operations platform. Use when
  managing tasks, writing SOPs, handling HR workflows, tracking team
  performance, or automating internal operations. Trigger on: "OpsDesk",
  "internal task", "SOP", "team task", "operations", "task management",
  "document", "internal process", "workflow automation", "ops".
---
# OpsDesk Arm Sub-Skill
## Task Priority Levels
| Priority | SLA | Color |
|---|---|---|
| P0 — Critical | 4 hours | Red |
| P1 — High | 24 hours | Orange |
| P2 — Medium | 3 days | Yellow |
| P3 — Low | 1 week | Green |

## Task States
`backlog → todo → in_progress → review → done | blocked | cancelled`

## SOP Template Structure
```markdown
# SOP: [Process Name]
**Owner**: [Role/Person]
**Last Updated**: [Date]
**Trigger**: When does this process start?
## Steps
1. ...
## Escalation
If X happens → notify Y within Z hours
## Success Criteria
Process complete when: ...
```

## Automated Ops (Supabase Edge Functions)
- `daily-standup-reminder`: 8am WAT → Slack message to all arm channels
- `overdue-task-alert`: check P0/P1 tasks past SLA → notify assignee + COO
- `weekly-kpi-digest`: Friday 5pm → auto-generate KPI summary → CEO + COO
- `new-lead-router`: new CRM lead → assign to correct arm → notify arm lead

## Document Types
- SOP (Standard Operating Procedure)
- Runbook (step-by-step for recurring technical processes)
- Policy (rules and guidelines)
- Template (reusable forms/documents)
- Meeting notes (stored with date + attendees)

## Access by Role
- `super_admin`: full read/write all arms
- `arm_admin`: full read/write their arm only
- `mentor/team member`: read all, write own tasks
