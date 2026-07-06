# CSRF & Race Condition Testing

**Category:** Web Application
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: two simultaneous authenticated sessions, permission to send rapid concurrent requests.
- Legal note: [Reference to program's authorized testing policy]

## 2. Overview
Cross-Site Request Forgery (CSRF) forces an authenticated user to execute unintended actions. Race conditions occur when concurrent requests exploit a time-of-check-to-time-of-use (TOCTOU) window, enabling double-spend, coupon abuse, OTP bypass, or privilege escalation. Combined, these can turn a state-changing endpoint into a critical bypass vector. Modern single-packet attacks allow dozens of requests to arrive at the server simultaneously, bypassing naive rate limits.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Turbo Intruder | latest (Burp ext) | BApp Store install | [PortSwigger](https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988) |
| Burp Suite | 2023.1+ | Download from site | [PortSwigger](https://portswigger.net/burp) |
| python3 | 3.8+ | `apt install python3` | [python.org](https://python.org) |

## 4. Step-by-Step Procedure

### 4.1 — CSRF Detection
1. Identify state-changing endpoints (password change, email update, transfer, delete).
2. Remove the CSRF token from the request and resend.
   - **Vulnerable** if the request is accepted.
3. Test for non-unique / static tokens — reuse a token across sessions.
4. Test Origin header bypass:
   - Remove Origin or Referer header
   - Change Origin to `null`
   - Change Origin to `attacker.com`

**Common CSRF bypass vectors:**
- Weak token validation (regex only checks prefix/suffix)
- Token stored in cookie and not tied to session
- `_csrf` cookie / param mismatch
- GET-based token leakage (token in URL → Referer leak)

### 4.2 — Race Condition with Turbo Intruder

**Single-packet attack script** (`race.py`):
```python
def queueRequests(target, wordlists):
    engine = RequestEngine(
        endpoint=target.endpoint,
        concurrentConnections=30,
        requestsPerConnection=100,
        pipeline=False
    )

    for i in range(20):
        engine.queue(target.req, i)
        engine.queue(target.req, i)
        engine.queue(target.req, i)

def handleResponse(req, interesting):
    table.add(req)
```

1. Send the request to Turbo Intruder.
2. Select "Single-packet attack" mode.
3. Target race windows: coupon redemption, gift-card creation, OTP verification, fund transfers.

### 4.3 — Double-Spend / Coupon Abuse
1. Capture a coupon-redemption POST request.
2. Queue 20–50 identical requests via Turbo Intruder's single-packet attack.
3. Check if the coupon was applied more than once (e.g., cart total exceeds expected discount).

### 4.4 — OTP Bypass via Race
1. Request an OTP code to your phone/email.
2. Simultaneously send multiple OTP verification requests with different guesses (or the same valid code before it is consumed).
3. If the server marks the OTP as used only after a delayed DB write, concurrent requests may all pass.

> **Tip:** Use `Connection: keep-alive` and HTTP/1.1 pipelining to minimize network jitter. The single-packet attack in Turbo Intruder bundles frames into one TCP packet.

## 5. Verification & Validation
- **CSRF:** Craft an HTML form PoC that auto-submits and triggers the action in an authenticated browser.
- **Race condition:** Confirm the side effect (e.g., coupon applied N times, balance increased by N×) exceeds the intended limit.

**Sample output (redacted):**
```
Coupon "WELCOME20" redeemed 5 times on single cart
Total discount applied: $100.00 (expected: $20.00)
```

## 6. Impact Assessment
- **CWE:** CWE-352 (CSRF) / CWE-362 (Race Condition)
- **CVSS v3.1:** 6.5 (Medium) for CSRF alone; 8.2 (High) for race + CSRF on financial operations
- **Real-world consequences:** Unauthorized fund transfer, coupon/discount abuse, account takeover, privilege escalation.

## 7. Mitigation & Defense Recommendations
- **CSRF:** Use anti-CSRF tokens bound to session; enforce SameSite=Strict cookies; validate Origin/Referer strictly.
- **Race conditions:** Use database-level pessimistic locks for sensitive operations; process requests atomically with unique transaction IDs; decrement inventory/balance before validation.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-10 | NEVER SUBMIT: logout CSRF alone — no security impact |

## 9. References
[^1]: PortSwigger Race Conditions — https://portswigger.net/web-security/race-conditions
[^2]: Turbo Intruder docs — https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988
[^3]: OWASP CSRF — https://owasp.org/www-community/attacks/csrf
[^4]: James Kettle Smashing the State Machine — https://portswigger.net/research/smashing-the-state-machine
