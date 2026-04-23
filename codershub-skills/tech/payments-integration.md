---
name: codershub-payments
description: >
  Sub-skill for all payment integration work at CodersHub. Covers MoMo (MTN,
  Orange via CinetPay/NotchPay), Stripe, PayPal, subscription management,
  webhook handling, XAF/USD currency conversion, and payment status tracking.
  Trigger on: "payment", "MoMo", "Stripe", "PayPal", "CinetPay", "NotchPay",
  "subscription", "webhook", "XAF", "billing", "invoice", "refund".
---
# Payments Sub-Skill
## Provider Priority (always show in this order in UI)
1. MTN MoMo / Orange Money (CinetPay)
2. Stripe (cards)
3. PayPal

## CinetPay Integration (MoMo)
```typescript
// packages/payments/providers/momo.ts
const CINETPAY_BASE = 'https://api-checkout.cinetpay.com/v2'
async function initMoMoPayment(amount: number, phone: string) {
  return fetch(`${CINETPAY_BASE}/payment`, {
    method: 'POST',
    body: JSON.stringify({
      apikey: process.env.CINETPAY_API_KEY,
      site_id: process.env.CINETPAY_SITE_ID,
      transaction_id: crypto.randomUUID(),
      amount, currency: 'XAF', description: 'CodersHub Payment',
      customer_phone_number: phone,
      channels: 'MOBILE_MONEY'
    })
  })
}
```
## Currency Rules
- Base currency: XAF (CFA Franc)
- Stripe/PayPal: convert XAF→USD using live rate (fetch daily, cache 1h)
- Always display XAF first, USD in parentheses: "5,000 XAF (~$8)"
## Webhook Security
- Stripe: verify `stripe-signature` header
- CinetPay: verify HMAC signature with `CINETPAY_SECRET`
- All webhooks: idempotency check against `payments.gateway_ref`
## Payment States
`pending → processing → completed | failed | refunded`
