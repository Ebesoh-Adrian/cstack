---
name: codershub-testing
description: >
  Sub-skill for testing at CodersHub. Use when writing unit tests, integration
  tests, or E2E tests for any arm or package. Trigger on: "test", "unit test",
  "integration test", "E2E", "Vitest", "Playwright", "mock", "test coverage",
  "spec file", "testing strategy".
---
# Testing Sub-Skill
## Testing Stack
- Unit/Integration: **Vitest** + React Testing Library
- E2E: **Playwright** (critical user flows only)
- API testing: **Hono test client** + Vitest

## Test File Location
```
apps/<arm>/__tests__/           # app-level tests
packages/<package>/src/*.test.ts # package-level tests
e2e/                            # Playwright E2E
```
## Unit Test Template
```typescript
import { describe, it, expect, vi } from 'vitest'
import { calculateEnrollmentFee } from '../lib/payments'
describe('calculateEnrollmentFee', () => {
  it('applies discount for early enrollment', () => {
    const fee = calculateEnrollmentFee({ plan: 'builder', earlyBird: true })
    expect(fee.xaf).toBe(12000) // 20% off 15000
  })
})
```
## Critical E2E Flows to Test
1. User signup → email verification → first login
2. Bootcamp enrollment → MoMo payment → confirmation
3. Assignment submission → mentor review → score received
4. Startup incubation application → status update notification
## Coverage Targets
- packages/payments: ≥90% coverage (money is critical)
- packages/auth: ≥90% coverage
- Other packages: ≥70% coverage
- Apps: ≥60% coverage (integration-focused)
