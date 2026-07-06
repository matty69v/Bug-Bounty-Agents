## Summary

Business logic abuse targets the assumptions developers make about how users interact with pricing, quantity, coupon, and refund systems. You do not break encryption or bypass auth. You exploit the gap between what the developer expects and what you can send. Negative quantities, decimal overflow, integer wrapping, coupon stacking races, and partial refund races all create direct financial loss. Every major e-commerce platform has paid bounties for these bugs because they produce verifiable dollar impact.

## Attacker Mindset

*"The developer assumes I will use the form correctly. I won't. They put a min="1" on the quantity input and assumed that would stop negative numbers. They never checked the server side. They assumed coupon codes are unique per user but the race window is 200 milliseconds. They assumed refunds are calculated from the current cart, not the original purchase. Every assumption is a payment I can steal."*

You start by reading every number field in every request. You look for quantity, price, discount, tax, shipping, total. You send negative numbers, zero, very large numbers, strings, arrays, objects. You send concurrent requests for coupon redemption. You buy one item, refund it, and check whether the system returns cash or store credit. You buy during a sale and refund after the sale ends to capture the price difference.

The most dangerous assumption: the frontend calculates the total and the backend trusts it. If the backend recalculates only "total = price * quantity" but does not validate sign or magnitude, you control the transaction value.

## Impact Amplification Strategy

You target four classes of pricing bugs concurrently:

1. **Negative value abuse**: Set quantity to -100 on an item with price $50. Cart total becomes -$5,000. You checkout and the system issues you a $5,000 refund.
2. **Integer overflow**: Set quantity to 9999999999 on a $10 item. The database stores a 32-bit integer. It wraps to a negative number. Your cart total drops to zero or negative.
3. **Coupon stacking race**: Send 50 simultaneous requests to apply a 50% off coupon. Multiple requests pass validation before any of them marks the coupon as used. You stack 25,000% discount. Your $100 cart costs $0.00.
4. **Refund arithmetic attack**: Buy a $1000 item during a 50% off sale (pay $500). Request a refund after the sale ends. If the system calculates refund based on current price ($1000) instead of purchase price, you receive $1000 back. Profit: $500.

You combine these. Use negative quantity to zero out a cart, then apply coupons to drive the total further negative, then checkout and collect the payout.

## Attack Chain

**Attack 1: Negative quantity checkout**

Target: `POST /api/cart/checkout`

Normal request:
```json
{
  "items": [
    {"product_id": "PROD-001", "quantity": 1, "price": 49.99}
  ]
}
```

Attack request:
```json
{
  "items": [
    {"product_id": "PROD-001", "quantity": -100, "price": 49.99}
  ]
}
```

If the system accepts negative quantity, your cart total becomes -$4,999. You checkout and receive a refund to your payment method. Repeat until detected.

**Attack 2: Decimal manipulation**

Target: `POST /api/cart/update`

```json
{
  "product_id": "PROD-001",
  "quantity": 1,
  "price": 0.00000001
}
```

If the backend does not validate that prices match the database, you reduce any item price to near zero. Buy $10,000 worth of merchandise for $0.01. You also try price as a string: `"price": "0"` bypasses numeric validation.

**Attack 3: Coupon race condition**

Use a script that sends 50 concurrent requests to apply the same coupon:

```
POST /api/cart/coupon
Cookie: session=abc123
Content-Type: application/json

{"code": "SAVE50"}
```

Send all 50 in parallel. The first request validates that the coupon is unused. Before it marks it used, 49 more requests also pass validation. Each applies 50% off. Result: the discount function chains 50 times reducing the total to near zero or negative. You capture the race consistently within a 100-300ms window.

**Attack 4: Partial refund race**

Target: `POST /api/orders/ORD-001/refund`

```json
{
  "items": [
    {"product_id": "PROD-001", "quantity": 1}
  ]
}
```

Send 10 identical refund requests simultaneously. If the system does not lock the order row during refund processing, multiple refunds process against the same item. You receive 10x the item value. You buy one $100 item, get $1000 back.

**Attack 5: Currency mismatch**

```json
{
  "amount": 100,
  "currency": "USD"
}
```

Change to:

```json
{
  "amount": 100,
  "currency": "VND"
}
```

100 Vietnamese Dong versus 100 US Dollars. If the backend stores prices in USD but processes payment in the submitted currency, you pay $0.004 instead of $100.

## CVSS Vector & Score

**CVSS: 7.5 High**

**Vector**: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N

**Note**: CVSS underscores business logic abuse. The technical score is 7.5 but the business impact is catastrophic. Expect to argue for critical severity in your report based on direct financial loss.

## Chaining Opportunities

| Bug Combination | Resulting Severity |
|---|---|
| Negative quantity + No transaction reversal | Instant $5,000 payout to attacker's card |
| Decimal overflow + Missing server-side validation | Buy $100,000 products for $0.01 |
| Coupon race + No per-user rate limit | Stack discounts to infinite negative value |
| Refund race + Sale-end timing | Extract profit from price fluctuations |
| Negative price + Store credit system | Convert negative balance to positive store credit |

Example chain: You buy a $500 item with a $100 coupon during checkout. You pay $400. You race the partial refund endpoint and receive $500 back (current price) while the system only reverses $400 from your payment. You keep the item and gain $100. You repeat 1000 times across different accounts. Profit: $100,000.

**Critical chain**: You identify the refund value is calculated from the current price, not the purchase price. You wait for a flash sale where prices drop 80%. You buy items at 80% off. After the sale, prices return to normal. You refund one item at full price. Profit. You automate this across 100 accounts with 10 items each, running every flash sale. You extract $50,000 per sale cycle with no detection because each account looks like a normal legitimate return.

## Report Template

**Title**: Business Logic Abuse: Negative Quantities Enable Unlimited Store Credit Theft

**Endpoint**: `POST /api/cart/checkout`

**Payload**:
```
POST /api/cart/checkout HTTP/1.1
Content-Type: application/json

{"items": [{"product_id":"PROD-001","quantity":-1,"price":500.00}]}
```

**Impact**: Direct $500 financial loss per attack iteration. No authentication bypass required. Any authenticated user can execute this. At scale, $500,000+ monthly loss exists before detection.

**Root cause**: The server accepts negative quantities in cart items. The total calculation `item.price * item.quantity` produces a negative value. The payment gateway processes negative totals as refunds. No server-side validation checks `item.quantity > 0`.

**Proof of concept**: 1) Authenticate as any user. 2) Add item PROD-001 (price $500) with quantity -1. 3) Cart total shows -$500. 4) Checkout triggers a $500 refund to the attached payment method. 5) Funds arrive within minutes.

**Remediation**: Validate all numeric fields server-side before processing. Enforce `quantity >= 1`, `price > 0`, `total >= 0` at the API layer. Use database-level constraints. Lock order rows during refund processing. Implement idempotency keys on refund and coupon endpoints.

## Business Risk

Pricing bugs cause direct cash loss. Every successful exploitation removes money from the company bank account:

- **Negative quantity attack**: $500 per iteration. Automated at 1 request per second = $43M annual loss potential
- **Coupon race**: 50% off unlimited times. A $100 cart costs $0.00. A $10M daily revenue company loses $5M per day
- **Refund arithmetic attack**: The company pays the difference between sale price and current price. On a $1000 item sold at $500, refund at $1000 costs $500 per transaction
- **Chargeback costs**: Even disputed transactions cost $25-100 per chargeback plus merchant processor penalties
- **Audit costs**: Forensic accounting after a pricing logic exploit costs $50,000-200,000 per incident
- **Platform suspension**: Payment processors (Stripe, PayPal) freeze accounts when abnormal refund patterns emerge

Total estimated risk: $500,000 to $10M per year depending on platform transaction volume. This vulnerability class produces the highest direct financial payouts in bug bounty programs because the loss is measurable in dollars, not abstract risk.
