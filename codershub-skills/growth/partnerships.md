---
name: codershub-partnerships
description: >
  Sub-skill for managing partnerships at CodersHub — university partnerships,
  corporate hiring partnerships, sponsorships, and international collaborations.
  Trigger on: "partnership", "sponsor", "university partner", "corporate
  partner", "HIBES", "collaboration", "MOU", "sponsorship", "hiring partner",
  "grant", "international partner".
---
# Partnerships Sub-Skill
## Partnership Types
| Type | Value Exchange | Owner |
|---|---|---|
| University (HIBES etc.) | Venue + students ↔ curriculum + jobs | CEO |
| Corporate hiring | Talent ↔ recruitment fee or sponsorship | CEO + CMO |
| Tech sponsor | Visibility ↔ credits/tools for students | COO + CMO |
| NGO/Foundation grant | Impact reporting ↔ funding | CEO |
| Media partner | Coverage ↔ event access + credits | CMO |
| African tech ecosystem | Co-events ↔ audience sharing | CEO + CMO |

## MOU Template Sections
1. Parties (CodersHub Innovations + Partner)
2. Purpose of collaboration
3. Obligations of each party
4. Duration and renewal terms
5. Financial terms (if any)
6. IP ownership of jointly created materials
7. Confidentiality clause
8. Termination conditions
9. Governing law (Cameroon law)
10. Signatures

## Outreach Message Template
```
Subject: Partnership Opportunity — CodersHub Innovations × [Company]

Hi [Name],

I'm [Your Name], [role] at CodersHub Innovations — Cameroon's leading tech
ecosystem building Africa's next generation of engineers and founders.

We're exploring partnerships with [company type] who share our mission.
Specifically, we'd love to [specific ask in 1 sentence].

[1 sentence on what we offer in return]

Would you be open to a 20-minute call this week?

[Signature]
```

## Active Partner Tracking
Store in CRM (`leads` table with `source: 'partnership'`)
Track: outreach date, response, meeting date, MOU status, activation date
