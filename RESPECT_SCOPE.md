# RESPECT SCOPE — Strict Program Compliance & Ethical Testing Guide

**Category:** Meta / Compliance
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites

- Target must be **explicitly listed as in-scope** on the program's policy page before any request is sent.
- You must be **enrolled** in the program on HackerOne, Bugcrowd, Intigriti, Immunefi, or have **written authorization** for independent programs.
- All automated and manual testing must **honor** the program's rate limits, safe harbor terms, and excluded vulnerability classes.
- **Legal note:** Testing outside authorized scope violates the Computer Fraud and Abuse Act (CFAA) in the US, Computer Misuse Act in the UK, and equivalent laws worldwide. "The AI/automation did it" is not a legal defense.[^Rule-3.1]

---

## 2. Overview

Scope compliance is the single most important discipline in bug bounty hunting. A single out-of-scope request can result in a **permanent ban** from the platform, legal action, or both. This guide covers the strict procedures for:

- Reading and interpreting program scope policies
- Using program-provided authentication aliases and custom headers correctly[^1]
- Rate limiting and request pacing to avoid disrupting target services
- Handling authentication tokens, session cookies, and researcher identity
- What to do when scope boundaries are ambiguous

Every instruction in this file is **non-negotiable**. Violating any single rule invalidates the entire testing engagement.

---

## 3. Required Verification Before Testing

### 3.1 Program Policy Checklist

Before sending a single packet, complete this checklist:

```
[ ] Program page READ completely — every word of the scope and rules
[ ] In-scope assets recorded (domains, wildcards, apps, APIs)
[ ] Out-of-scope assets recorded (check for third-party services the company uses)
[ ] Out-of-scope vulnerability types recorded (e.g., "no DoS", "no social engineering")
[ ] Safe harbor clause confirmed present
[ ] Bounty range and minimum severity requirements noted
[ ] Any special authentication instructions noted (aliases, test accounts, headers)
[ ] Rate limit or automation policy noted
[ ] Any excluded testing methods noted (e.g., "no automated scanning")
```

**If any of these is unclear, STOP and ask the program or triager for clarification.** Do not guess.

### 3.2 Asset Scope Verification

Every domain, subdomain, and endpoint you test must pass this test:

```
1. Is the domain listed in the program's in-scope table?     → YES to continue
2. Is the domain excluded in the out-of-scope section?       → NO to continue
3. Is the domain a third-party service (Stripe, Auth0, etc.)? → STOP — out of scope
4. Is the domain a staging/dev environment?                   → Check program policy specifically
5. Is the wildcard pattern satisfied? (e.g., *.target.com)    → Verify match
```

**Use the `/scope` command to verify every asset before testing it.**[^Rule-5.4]

---

## 4. Authentication & Researcher Identity

### 4.1 HackerOne Alias Email

HackerOne provides a **unique alias email** for each program you participate in. This alias is linked to your HackerOne identity and must be used when registering test accounts:

```
Your HackerOne alias: researcher_abc123@wearehackerone.com
Program-specific alias (if provided): researcher_abc123+programname@wearehackerone.com
```

**Rules for alias usage:**

| Rule | Description |
|------|-------------|
| **Always use the alias** | Never use a personal email to register test accounts |
| **Verify the alias** | Check your HackerOne profile → "Alias Email" section before starting |
| **Program-specific aliases** | Some programs provide a dedicated alias for their scope — use that exclusively |
| **No identity concealment** | Never attempt to hide your researcher identity from the program |
| **One alias per program** | Use the same alias consistently so the program can identify your testing traffic |

**Why this matters:** The alias allows the program's security team to correlate your testing activity with your researcher profile. If they see suspicious traffic from an unknown email, they may block it or report it. Using the alias prevents false positives in their detection systems and protects you from being mistaken for a malicious attacker.[^1]

### 4.2 Custom Headers Required by Programs

Some programs require or request specific HTTP headers to be sent with every testing request. These headers identify your traffic as authorized research.

**Common program-specific headers:**

| Header | Value Example | Program Type | Purpose |
|--------|---------------|--------------|---------|
| `X-HackerOne-Research` | `researcher_abc123` | HackerOne | Identifies authorized researcher traffic |
| `X-Identity` | `researcher_name` | Various | Researcher identification |
| `X-Bugcrowd-Research` | `username` | Bugcrowd | Authorized testing identification |
| `Authorization` | `Bearer program_specific_token` | Various | Program-issued API token |
| Custom program header | As specified in scope | Per program | Defined in program rules |

**Procedure:**

```bash
# Add custom headers to every request
# Example with curl:
curl -X GET "https://in-scope.target.com/api/endpoint" \
  -H "X-HackerOne-Research: researcher_abc123" \
  -H "User-Agent: Mozilla/5.0 (compatible; ResearchBot/1.0; +https://hackerone.com/researcher_abc123)" \
  --max-time 10

# Example with httpx:
httpx -l targets.txt \
  -H "X-HackerOne-Research: researcher_abc123" \
  -H "User-Agent: Mozilla/5.0 (compatible; ResearchBot/1.0)" \
  -status-code -title

# Example with ffuf:
ffuf -u "https://target.com/FUZZ" \
  -w wordlist.txt \
  -H "X-HackerOne-Research: researcher_abc123" \
  -ac -t 10
```

> **Critical:** If a program specifies a custom header, you **MUST** include it in every request. Missing this header may cause your traffic to be treated as unauthorized, resulting in IP blocking, account suspension, or legal action.

### 4.3 Program-Provided Test Accounts

If the program provides dedicated test accounts:

```
[ ] Use the EXACT credentials provided — do not modify the account
[ ] Do not change the account password unless explicitly permitted
[ ] Do not use the account to access features outside the stated testing scope
[ ] Do not share the account credentials with anyone
[ ] Delete/clear any PII created during testing before reporting
```

If the program does NOT provide test accounts and requires authentication:

```
[ ] Register using your HackerOne alias email
[ ] Use a strong, unique password (not related to the target)
[ ] Do not use a real phone number unless necessary and safe
[ ] Use a burner/VoIP number if phone verification is required
[ ] Delete the account after testing is complete (if possible)
```

---

## 5. Rate Limiting & Request Pacing

### 5.1 Default Rate Limits

| Scenario | Default Rate | When to Slow Down |
|----------|-------------|-------------------|
| Directory/parameter fuzzing | 10-20 req/sec with `-t 10` | If you see 429, 503, or response time spikes |
| Authenticated API testing | 5-10 req/sec | If endpoints manage user data or payments |
| Login/authentication testing | 1 req/5 sec minimum | NEVER brute-force without permission |
| Password spray | 1 req/30 min per user | Default safe delay (Rule-15)[^Rule-15] |
| Port scanning | 50 ports/sec per host | Slower for production targets |

### 5.2 Program-Specific Rate Limits

Some programs explicitly state rate limits in their policy:

```
"If you are rate limited, slow down immediately."
"If you cause a service disruption, testing privileges will be revoked."
"Automated scanning is limited to [N] requests per second."
```

**If a program gives you a rate limit number, respect it exactly.** Do not exceed it even by 10%.

### 5.3 Hard Stop Signals

Stop all testing immediately if you observe any of these:

| Signal | Action |
|--------|--------|
| HTTP 429 Too Many Requests | Stop. Wait 60 seconds. Reduce rate by 50%. |
| HTTP 503 Service Unavailable | Stop. Wait 120 seconds. Reduce rate by 75%. |
| Response times increasing by >200% | Stop. Your traffic is impacting performance. |
| Error rate >5% of requests | Stop. Check if you're overwhelming the service. |
| WAF blocking your IP | Stop. Switch to passive techniques only. |
| Program contacts you about traffic | Stop immediately and respond professionally. |

---

## 6. Scope Boundaries — Hard Rules

### 6.1 Never Test These

These are **always out of scope** unless the program explicitly lists them in-scope with specific conditions:

```
Denial of Service (DoS/DDoS) of any kind
Physical security attacks (premises, locks, badge cloning)
Social engineering of employees (phishing, vishing, pretexting)
Extortion or threats (implied or explicit)
Accessing or modifying another user's data without authorization
Storing, sharing, or exfiltrating real user PII beyond PoC needs
Public disclosure of unpatched vulnerabilities
Testing third-party services the company uses but doesn't own
Testing in production during peak business hours (reasonable effort)
Automated scanning of login endpoints without explicit permission
Password brute-force without explicit permission
```

### 6.2 The Third-Party Service Rule

> "If the company USES it but doesn't OWN it → it's out of scope."

Common out-of-scope third-party services:
- Stripe / Braintree / PayPal payment processing
- Auth0 / Okta / Google Auth (unless self-hosted)
- Salesforce / Zendesk / Intercom instances
- Cloud infrastructure (AWS/Azure/GCP) unless specifically listed
- CDN services (Cloudflare, Akamai, Fastly) unless specifically listed

**Exception:** If the program lists the third-party service as in-scope AND you have permission from both the program and the third party, you may test it.

### 6.3 Wildcard Scope Interpretation

When a program uses wildcard scope like `*.target.com`:

```
✅ IN SCOPE:  app.target.com, api.target.com, admin.target.com, www.target.com
✅ IN SCOPE:  subdomain.target.com (any depth, any subdomain)
❌ OUT:       target-competitor.com (different domain entirely)
❌ OUT:       target.com.someotherdomain.com (domain confusion — check ownership)
❌ OUT:       *.com (if badly configured wildcard — verify)
❌ OUT:       thirdparty.target.com (check if it's a third-party SaaS the company uses)
```

**Always verify domain ownership.** A domain pointing to a company's brand but not owned by them is out of scope. Use WHOIS lookups to confirm.

### 6.4 Staging, Dev, and Test Environments

| Environment | Default Status | Action |
|-------------|---------------|--------|
| production.domain.com | ✅ In scope (if domain is in scope) | Standard testing |
| staging.domain.com | ❌ Out of scope unless listed | Check scope explicitly |
| dev.domain.com | ❌ Out of scope unless listed | Check scope explicitly |
| test.domain.com | ❌ Out of scope unless listed | Check scope explicitly |
| internal.company.com | ❌ Almost always out of scope | Do not test |
| *.local, *.internal | ❌ Internal naming | Do not test |

**If you discover a staging/dev environment during recon:** Do NOT test it unless it is explicitly listed in the program scope. Document it and note it to the program as an observation (not a finding).

---

## 7. Data Handling & Privacy

### 7.1 PII Handling Rules

```
[ ] NEVER exfiltrate real user data beyond minimal PoC proof
[ ] ALWAYS redact PII in screenshots and logs (cover names, emails, addresses, phone numbers)
[ ] NEVER store real user data locally after testing
[ ] NEVER share real user data with third parties
[ ] ALWAYS use [REDACTED] placeholders in reports
[ ] ALWAYS use test accounts created by YOU (not real users) for PoC
```

### 7.2 Screen Capture & Evidence Rules

When capturing evidence for reports:

```
[ ] Screenshots show ONLY the relevant response/UI element
[ ] Screenshots exclude browser bookmarks, other tabs, personal data
[ ] All PII is blurred/redacted before submission
[ ] HTTP request/response dumps have tokens and cookies replaced with [REDACTED_TOKEN]
[ ] No full-page screenshots of admin panels with user lists
```

---

## 8. Program-Specific Compliance by Platform

### 8.1 HackerOne

- **Alias email:** Must use `@wearehackerone.com` alias for all test account registrations[^1]
- **Research header:** `X-HackerOne-Research: your_username` recommended for all requests
- **Safe harbor:** Explicitly stated in policy — researchers are protected if scope is followed
- **Disclosure:** 30-day disclosure window standard (check program policy for variations)
- **Retesting:** Some programs offer bounties for fix verification
- **Disputes:** Mediation available through HackerOne if program rejects a valid report
- **Signal/Impact:** Your reputation scores affect future program invitations

### 8.2 Bugcrowd

- **VRT classification:** Use Vulnerability Rating Taxonomy for severity; accuracy affects your reputation
- **Crowd analysts:** Triage is handled by Bugcrowd analysts before the program sees the report
- **Rate limits:** Bugcrowd programs often have specific rate limit rules — check carefully
- **Safe harbor:** Standard safe harbor applies when following scope
- **Priority rating:** P1 (Critical) through P5 (Informational) — be precise

### 8.3 Intigriti

- **GDPR compliance:** European platform with strong GDPR/privacy requirements — extra care with PII
- **Video evidence:** Intigriti triagers prefer video PoCs for complex bugs
- **Safe harbor:** Enforced — comfortable testing environment
- **CVSS v3.1/v4:** Standard scoring; newer programs accept v4

### 8.4 Immunefi (Web3/Smart Contracts)

- **Code first:** Reports must include root cause in code with Foundry PoC
- **Economic impact:** Severity is tied to quantified financial risk ($ at risk)
- **Disclosure:** Strict disclosure timelines — follow exactly
- **No theoretical bugs:** Must demonstrate actual exploit, not just "could be exploited"

---

## 9. Authentication Token & Session Handling

### 9.1 Token Security Rules

```
[ ] Tokens are NEVER committed to git, included in logs, or shared via unencrypted channels
[ ] Tokens are stored in environment variables or .private/ directory (gitignored)
[ ] Tokens/cookies are redacted from all PoC evidence and report attachments
[ ] Session tokens are invalidated after testing is complete
[ ] API keys are stored encrypted at rest
```

### 9.2 Session Management Procedure

```bash
# Safe session storage
mkdir -p .private
chmod 700 .private
echo 'export BBHUNT_COOKIE="session=eyJhbGciOi..."' > .private/session.sh
source .private/session.sh

# Use session in requests
curl -X GET "https://target.com/api/endpoint" \
  -H "Cookie: $BBHUNT_COOKIE" \
  -H "X-HackerOne-Research: researcher_abc123"

# Clean up after session
unset BBHUNT_COOKIE
rm -f .private/session.sh
```

> **Tip:** Use environment variables or `.env` files (gitignored) to manage tokens. Never hardcode tokens in scripts or command history.

---

## 10. Incident Response — If Something Goes Wrong

### 10.1 Accidental Out-of-Scope Request

If you accidentally send a request to an out-of-scope asset:

```
1. STOP all testing immediately
2. Document the incident (what was sent, when, to which asset)
3. Contact the program's security team / triager IMMEDIATELY
4. Disclose the incident fully and apologize
5. Delete any data accidentally collected
6. Wait for the program to respond before resuming testing
```

Most programs will appreciate the transparency. Covering it up will result in a permanent ban if discovered.

### 10.2 Accidental Data Access

If you accidentally access another user's real data:

```
1. STOP accessing immediately — do not scroll, read, or download more
2. Do not store, copy, or share the data
3. Document what was seen (without including the actual data in your notes)
4. Report the incident to the program's security team
5. Delete any cached/buffered data from your tools
6. Follow the program's instructions for handling the data
```

### 10.3 Service Disruption

If your testing causes a service disruption:

```
1. STOP all testing immediately
2. Document the disruption (time, duration, affected endpoints)
3. Contact the program's security team with the incident report
4. Do not resume testing until the program confirms it's safe
5. Review and adjust your rate limits before resuming
```

---

## 11. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-2.1 | READ FULL SCOPE FIRST — verify every asset before testing |
| Rule-3.1 | Engagement context — authorized testing only, safe harbor |
| Rule-3.2 | No unauthorized actions — never test out-of-scope, DoS, or social-engineer |
| Rule-5.4 | CHECK SCOPE EXPLICITLY — not just "does this look like the target?" |
| Rule-6.5 | 5-minute rule — don't waste time on dead surface |
| Rule-6.16 | VALIDATE BEFORE WRITING — run 7Q gate before reporting |
| Rule-7.4 | Rate limit / lockout respect in credential testing |
| Rule-10 | NEVER SUBMIT LIST — missing security headers, self-XSS, etc. |
| Rule-11.8 | Don't combine separate bugs into one report |
| Rule-15 | Credential attack pipeline — program policy must explicitly allow |
| Rule-15.HG | Hard guards: typed-hostname confirmation, lockout warning, audit log |
| Rule-15.LG | Legal guardrails: no plaintext breach passwords, stop on first hit |

---

## 12. References

[^1]: HackerOne. "Using Your HackerOne Alias Email." HackerOne Support. https://docs.hackerone.com/en/articles/8481145-using-your-hackerone-alias-email. Accessed 2026-07-06.
[^2]: HackerOne. "HackerOne Researcher Guidelines." HackerOne. https://www.hackerone.com/sites/default/files/2024-01/HackerOne-Researcher-Guidelines.pdf. Accessed 2026-07-06.
[^3]: Bugcrowd. "Researcher Resources & Program Scope." Bugcrowd Docs. https://docs.bugcrowd.com/docs/researcher-resources. Accessed 2026-07-06.
[^4]: Intigriti. "Researcher Code of Conduct." Intigriti. https://www.intigriti.com/researcher-code-of-conduct. Accessed 2026-07-06.
[^5]: Immunefi. "Immunefi Security Researcher Handbook." Immunefi. https://immunefi.com/researcher-handbook/. Accessed 2026-07-06.
[^6]: OWASP. "Testing Checklist." OWASP Testing Guide. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-07-06.
[^7]: ProjectDiscovery. "httpx Documentation." https://github.com/projectdiscovery/httpx. Accessed 2026-07-06.
[^Rule-2.1]: Internal rule — READ FULL SCOPE FIRST. See FOLLOW_ME_IM_INSTRUCTIONS.md.
[^Rule-3.1]: Internal rule — Engagement Context / Authorization. See FOLLOW_ME_IM_INSTRUCTIONS.md §3.
[^Rule-5.4]: Internal rule — CHECK SCOPE EXPLICITLY. See FOLLOW_ME_IM_INSTRUCTIONS.md §2 Rule 4.
[^Rule-6.5]: Internal rule — 5-minute rule. See FOLLOW_ME_IM_INSTRUCTIONS.md §2 Rule 5.
[^Rule-15]: Internal rule — Credential Attack Pipeline Legal Guardrails. See FOLLOW_ME_IM_INSTRUCTIONS.md §15.
[^Rule-15.HG]: Internal rule — Hard Guards. See FOLLOW_ME_IM_INSTRUCTIONS.md §15 Stage 4 — Hard Guards.
[^Rule-15.LG]: Internal rule — Legal Guardrails. See FOLLOW_ME_IM_INSTRUCTIONS.md §15 — Legal Guardrails.

---

*End of file — Strict Compliance. No exceptions.*
