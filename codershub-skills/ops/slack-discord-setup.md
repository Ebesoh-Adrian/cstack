---
name: codershub-slack-discord
description: >
  Sub-skill for Slack and Discord setup and management at CodersHub. Use when
  configuring channels, bots, webhooks, or community management on these
  platforms. Trigger on: "Slack setup", "Discord setup", "channel structure",
  "Slack bot", "Discord bot", "community Discord", "team Slack", "webhook".
---
# Slack & Discord Sub-Skill
## Slack Workspace: Team-Internal
### Channel Structure
```
#general — company-wide announcements (admin-only post)
#all-hands — CEO updates, major milestones
#ops-daily — async daily standup
#incidents — production alerts (bot-only + team)
#deployments — automated deploy notifications
#devcore-team / #labs-team / etc. — arm channels
#design-reviews — DesignHub design feedback
#random — culture, memes, wins
```
## Discord Server: Community-Facing
### Channel Structure
```
📢 announcements (admin-only)
📋 rules-and-info
👋 introductions
── DevCore ──
#devcore-general
#devcore-help (Q&A)
#devcore-projects (showcase)
── Labs ──
#labs-general
#founder-chat
── Community ──
#general-tech
#jobs-and-opportunities
#resources
── Events ──
#upcoming-events
#event-recordings
```
## Slack Webhooks for Automation
```typescript
// packages/notifications/channels/slack.ts
export async function sendSlack(channel: string, message: string) {
  await fetch(process.env.SLACK_WEBHOOK_URL, {
    method: 'POST',
    body: JSON.stringify({ channel, text: message })
  })
}
```
