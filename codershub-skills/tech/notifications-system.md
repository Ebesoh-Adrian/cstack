---
name: codershub-notifications
description: >
  Sub-skill for the CodersHub notification system. Use when adding new
  notification triggers, setting up WhatsApp messages, email templates,
  Slack/Discord bots, or in-app notifications. Trigger on: "notification",
  "WhatsApp message", "email template", "Slack alert", "Discord bot",
  "notify user", "send message", "trigger alert", "push notification".
---
# Notifications Sub-Skill
## Channel Priority
1. WhatsApp (primary for users in Cameroon)
2. In-app (Supabase Realtime)
3. Email (Resend)
4. Slack/Discord (internal/community)

## WhatsApp Message (Meta Cloud API)
```typescript
// packages/notifications/channels/whatsapp.ts
export async function sendWhatsApp(to: string, template: string, params: string[]) {
  await fetch(`https://graph.facebook.com/v18.0/${process.env.WHATSAPP_PHONE_NUMBER_ID}/messages`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${process.env.WHATSAPP_TOKEN}` },
    body: JSON.stringify({
      messaging_product: 'whatsapp', to,
      type: 'template',
      template: { name: template, language: { code: 'en' },
        components: [{ type: 'body', parameters: params.map(p => ({ type: 'text', text: p })) }]
      }
    })
  })
}
```
## Email Template (Resend)
```typescript
import { Resend } from 'resend'
const resend = new Resend(process.env.RESEND_API_KEY)
await resend.emails.send({
  from: 'CodersHub <hello@codershublabs.com>',
  to: userEmail,
  subject: subjectEN, // also send FR version if user.lang === 'fr'
  react: <EnrollmentConfirmEmail name={name} cohort={cohort} />
})
```
## Adding a New Notification Trigger
1. Add trigger to `packages/notifications/triggers/<event>.ts`
2. Define channels in the trigger map (see master SKILL.md §7)
3. Create WhatsApp template in Meta Business Portal
4. Create email template in `packages/notifications/emails/<event>.tsx`
5. Add FR translation of all copy
