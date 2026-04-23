---
name: codershub-feature-spec
description: >
  Sub-skill for writing feature specifications at CodersHub. Use when designing
  a new feature, documenting requirements, creating user stories, or defining
  acceptance criteria before development starts. Trigger on: "feature spec",
  "write a spec", "feature requirements", "user story", "acceptance criteria",
  "product requirement", "PRD", "design a feature".
---
# Feature Spec Sub-Skill
## Feature Spec Template
```markdown
# Feature: [Name]
**Arm**: [DevCore / Labs / etc.]
**Author**: [Role/Name]
**Date**: YYYY-MM-DD
**Status**: draft | in_review | approved | in_dev | shipped

## Problem Statement
What problem does this solve for the user?

## User Story
As a [role], I want to [action] so that [outcome].

## Acceptance Criteria
- [ ] Given [context], when [action], then [result]
- [ ] ...

## Design Notes
Link to Figma mockup: [url]
Key UI states: loading / empty / error / success

## Technical Notes
- DB changes: [new tables / columns / migrations]
- API changes: [new routes / modified routes]
- New notifications: [channels + triggers]
- i18n: [new keys needed in EN + FR]

## Out of Scope
What this feature explicitly does NOT do.

## Success Metrics
How will we know this feature is working?
```
## Feature Sizing Guide
| Size | Dev Time | Description |
|---|---|---|
| XS | <1 day | Text change, minor UI tweak |
| S | 1–3 days | New form, simple CRUD page |
| M | 3–7 days | New feature with DB + UI |
| L | 1–2 weeks | Complex feature, multi-component |
| XL | 2+ weeks | New arm, major system change |
