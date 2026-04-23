---
name: codershub-devcore
description: >
  Sub-skill for the DevCore arm — CodersHub's engineering bootcamp program.
  Use when working on cohort management, curriculum design, student enrollment,
  assignment systems, grading, certificates, mentor assignment, or HIBES
  university partnership features. Trigger on: "bootcamp", "cohort", "DevCore",
  "curriculum", "enrollment", "assignment", "grading", "certificate", "student",
  "mentor assignment", "HIBES", "training program".
---
# DevCore Arm Sub-Skill
## Core Entities
`cohorts → enrollments → modules → assignments → submissions → certificates`

## Cohort Lifecycle
```
draft → open_enrollment → in_progress → completed → archived
```
## Curriculum Structure
- Cohort duration: 12–16 weeks
- Modules: 8–12 per cohort
- Each module: 1 theory session + 1 practical assignment
- Final project: 3-week capstone (team of 2–3)

## Enrollment Flow
1. Student applies via DevCore landing page form
2. Lead created in CRM (`source: 'devcore_enrollment'`)
3. Payment triggered (MoMo first, Stripe/PayPal option)
4. On payment success → `enrollments` row created, WhatsApp confirmation sent
5. Student gets portal access with DevCore role

## Assignment Grading
```typescript
// Score range: 0–100
// Passing grade: ≥60
// Mentor leaves feedback in submissions.feedback (max 500 chars)
// Auto-notification to student on grade publish
```
## Certificate Generation
- Auto-generated on cohort completion (all assignments ≥60)
- PDF with student name, cohort name, completion date, QR verification code
- Stored in Supabase Storage + URL saved in `enrollments.certificate_url`

## HIBES Partnership
- HIBES students get 30% discount (coupon code: `HIBES2024`)
- Verify student ID before applying discount
- Joint cohorts: HIBES provides venue, CodersHub provides curriculum + mentors
