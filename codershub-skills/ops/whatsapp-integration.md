---
name: codershub-whatsapp
description: >
  Sub-skill for WhatsApp Cloud API integration at CodersHub. Use when
  setting up WhatsApp message templates, configuring the WhatsApp business
  account, sending broadcasts, or building WhatsApp-based notification flows.
  Trigger on: "WhatsApp", "WhatsApp API", "WhatsApp template", "broadcast",
  "WhatsApp notification", "Meta Business", "WhatsApp message", "send WhatsApp".
---
# WhatsApp Integration Sub-Skill
## Setup Requirements
1. Meta Business Account verified
2. WhatsApp Business API app created in Meta Developer Portal
3. Phone number registered + verified
4. `WHATSAPP_TOKEN` + `WHATSAPP_PHONE_NUMBER_ID` in `.env`

## Message Templates (must be approved by Meta)
Templates needed:
- `enrollment_confirmation` — "Bonjour {name}! Votre inscription à {cohort} est confirmée."
- `payment_received` — "Payment of {amount} XAF received. Ref: {ref}"
- `assignment_reminder` — "Hey {name}, your assignment '{title}' is due in {hours}h"
- `event_reminder` — "Reminder: '{event}' starts tomorrow at {time}"
- `welcome_new_member` — "Welcome to CodersHub, {name}! 🚀"
- `incubation_update` — "Update on your startup application: {status}"

## Broadcast Lists Strategy
- Max 256 recipients per broadcast
- Segment by: arm, cohort, role, city
- Always include opt-out instructions ("Reply STOP to unsubscribe")

## Webhook Setup
```typescript
// Verify WhatsApp webhook (GET)
app.get('/api/webhooks/whatsapp', (c) => {
  const mode = c.req.query('hub.mode')
  const token = c.req.query('hub.verify_token')
  const challenge = c.req.query('hub.challenge')
  if (mode === 'subscribe' && token === process.env.WHATSAPP_VERIFY_TOKEN)
    return c.text(challenge)
  return c.text('Forbidden', 403)
})
```
