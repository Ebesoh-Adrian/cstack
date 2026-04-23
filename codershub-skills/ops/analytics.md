---
name: codershub-analytics
description: >
  Sub-skill for analytics and data tracking at CodersHub. Use when setting up
  tracking, building dashboards, interpreting metrics, or making data-driven
  decisions. Trigger on: "analytics", "tracking", "metrics", "dashboard",
  "data", "report", "KPI tracking", "conversion", "funnel", "Google Analytics",
  "Posthog", "event tracking".
---
# Analytics Sub-Skill
## Analytics Stack
- **Product analytics**: PostHog (self-hostable, privacy-friendly)
- **Web analytics**: Plausible (GDPR-compliant, no cookies)
- **Revenue analytics**: Custom Supabase queries + dashboard
- **Error tracking**: Sentry

## Key Events to Track (PostHog)
```typescript
// User acquisition
posthog.capture('signup_completed', { source, arm })
posthog.capture('first_login')

// Enrollment funnel
posthog.capture('cohort_page_viewed', { cohort_id })
posthog.capture('enrollment_form_started')
posthog.capture('payment_initiated', { gateway, amount_xaf })
posthog.capture('enrollment_completed', { cohort_id, gateway })

// Engagement
posthog.capture('assignment_submitted', { module_id })
posthog.capture('community_post_created')
posthog.capture('event_rsvp', { event_id })
posthog.capture('mentorship_requested')
```
## Key Dashboards to Build
1. **Revenue dashboard**: MRR, ARR, revenue by arm, gateway split (XAF vs USD)
2. **Enrollment funnel**: page view → form start → payment → enrolled
3. **Community health**: MAM, post engagement, event attendance
4. **Team ops**: task completion, sprint velocity, incident response times

## Data-Driven Decision Rules
- Always run campaigns for minimum 2 weeks before judging performance
- A/B test CTAs before changing them permanently
- Never make pricing changes without at least 4 weeks of data
