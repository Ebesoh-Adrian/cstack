---
name: codershub-referral
description: >
  Sub-skill for CodersHub's referral and ambassador program — turning community
  members into growth channels. Trigger on: "referral", "referral program",
  "ambassador", "refer a friend", "word of mouth", "affiliate", "invite code",
  "community growth hack", "refer and earn".
---
# Referral & Ambassador Program Sub-Skill

## Referral Program Structure
Every member gets a unique referral code (e.g., `JOHN-CH24`).

**Rewards when referral enrolls in a paid program:**
- Referrer: 10% of enrollment fee as account credit (usable toward any plan)
- Referee: 5% discount on their first enrollment

**Referral tracking in DB:**
```sql
-- Add to profiles table
referral_code    TEXT UNIQUE   -- auto-generated on signup
referred_by      UUID          -- FK to profiles.id of referrer
referral_count   INTEGER DEFAULT 0
referral_credit_xaf INTEGER DEFAULT 0
```

## Ambassador Program (Top Referrers)
Members with 5+ successful referrals become **CodersHub Ambassadors**:
- `Ambassador` badge on HubConnect profile
- Free annual membership (worth XAF 60,000)
- Early access to new cohort spots
- Featured in community content ("Our Ambassadors" spotlight)
- Invited to Ambassador-only strategy calls with CMO

## Campus Ambassador Program
Students at partner universities (HIBES + others) who represent CodersHub:
- Discount code for their campus (10% off for all their referrals)
- Dedicated Slack channel `#campus-ambassadors`
- Monthly virtual meetup with CMO
- Paid stipend for active ambassadors: XAF 15,000–30,000/month based on results

## Referral Sharing Flow
1. Member visits `/portal/referrals`
2. Sees their unique code + share buttons
3. Share options: WhatsApp (pre-written message), copy link, Instagram story template
4. Dashboard shows: referred count, converted count, credit earned

## WhatsApp Share Template
```
Hey! 👋 I've been learning at CodersHub Innovations —
Africa's best engineering bootcamp & tech community.

Use my code [CODE] to get 5% off your enrollment 🎓

[enrollment link]
```
