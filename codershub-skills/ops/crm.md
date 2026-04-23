---
name: codershub-crm
description: >
  Sub-skill for CodersHub's CRM — lead management, contact tracking, follow-up
  sequences, conversion tracking, and pipeline management. Trigger on: "lead",
  "CRM", "prospect", "contact", "follow-up", "pipeline", "conversion", "lead
  source", "lead status", "sales", "outreach".
---
# CRM Sub-Skill
## Lead Sources
`organic_search | social_media | whatsapp_broadcast | referral | event | partner | direct`

## Lead Lifecycle
```
new → contacted → qualified → proposal_sent → enrolled/converted | lost
```
## Lead Routing by Arm
- "bootcamp", "course", "training" → DevCore arm lead
- "startup", "incubation", "idea" → Labs arm lead
- "design", "brand", "website" → DesignHub arm lead
- "research", "paper" → TechSpire arm lead
- "community", "membership" → HubConnect arm lead

## Follow-up Sequence (new lead)
- Day 0: Instant WhatsApp welcome message
- Day 1: Personalized email with relevant arm info
- Day 3: Follow-up if no response
- Day 7: Final outreach + resource (blog post/video)
- Day 14: Move to `dormant` if no engagement

## Lead Qualification Criteria
- Has a specific goal in mind (not just "browsing")
- Is in target age range (17–35 for student programs)
- Has basic access to device + internet
- Expressed interest in specific arm/program

## CRM Automations (Supabase Edge Functions)
- Auto-assign leads based on keyword in inquiry
- WhatsApp message on new lead
- Slack notification to arm lead on qualified lead
- Weekly lead report to CMO
