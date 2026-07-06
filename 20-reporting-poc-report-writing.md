# Writing Effective PoC Bug Bounty Reports

**Category:** Reporting & Communication
**Sub-Category (if any):** Bug Bounty Submission
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Report only findings that are reproducible, testable, and within the authorized scope.
- Legal note: [Reference to internal rule]^[Rule-11.1]

## 2. Overview
A well-structured proof-of-concept (PoC) report is the critical deliverable that transforms a technical finding into a clear, actionable vulnerability disclosure. Program triage teams receive hundreds of submissions daily — reports that lack clarity, omit steps, use theoretical language, or exceed word limits are quickly triaged as low-quality or spam. This guide provides a rigorous template aligned with HackerOne/Hacker101 standards, the internal 7Q gate, and strict formatting rules (≤600 words, concrete PoC, no hypotheticals). Every report must demonstrate the full exploit chain with reproducible evidence and clear business impact.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| curl | v8.0 | `apt install curl` | [Link][^curl-source] |
| python3 | v3.11 | `apt install python3` | [Link][^python-source] |
| screenrecorder (OBS/peek) | Latest | `apt install obs-studio` | [Link][^obs-source] |
| Burp Suite Community | v2024.x | Download from portswigger.net | [Link][^burp-source] |

## 4. Step-by-Step Procedure

### 4.1 Run the 7Q Gate
Before writing any report, answer these 7 questions. If any answer is "No," do not submit.

1. Is the finding within scope? (Yes/No)
2. Is it reproducible in a fresh environment? (Yes/No)
3. Is there a demonstrated security impact? (Yes/No)
4. Is the attack chain fully documented (no leaps)? (Yes/No)
5. Are all technical claims backed by evidence? (Yes/No)
6. Is the report under 600 words? (Yes/No)
7. Can the reader independently reproduce from your steps? (Yes/No)

> **Tip:** The 7Q gate is non-negotiable. Reports failing any gate item must be abandoned or reworked.

### 4.2 Report Template

```
─────────────────────────────────────────────────────
VULNERABILITY: [Short Title]
─────────────────────────────────────────────────────

TYPE:           [XSS | SQLi | IDOR | SSRF | etc.]
SEVERITY:       [Critical | High | Medium | Low | Info]
CVSS:           [e.g. 8.2 — AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N]
AFFECTED:       [Endpoint URL or component path]

─────────────────────────────────────────────────────
SUMMARY (1-2 sentences)
─────────────────────────────────────────────────────
[E.g., "The /api/users/:id/profile endpoint discloses all other 
users' PII because the id parameter is not validated against the 
authenticated user's identity."]

─────────────────────────────────────────────────────
STEPS TO REPRODUCE (numbered, concrete)
─────────────────────────────────────────────────────
1. Log in as user "victim@example.com" (password: password123).
2. Intercept GET request to /api/users/me/profile with Burp Suite.
3. Modify the request: GET /api/users/42/profile
4. Forward the request.
5. Observe that the response includes full PII of user ID 42
   (name, email, phone, DOB).

─────────────────────────────────────────────────────
PROOF OF CONCEPT (evidence)
─────────────────────────────────────────────────────

--- HTTP Request ---
GET /api/users/42/profile HTTP/1.1
Host: target.com
Cookie: session=xxx

--- HTTP Response (truncated) ---
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 42,
  "email": "victim2@example.com",
  "phone": "+1-555-0199",
  "name": "John Doe",
  "dob": "1980-05-12"
}

--- Curl Replay ---
curl -s -b "session=xxx" \
  "https://target.com/api/users/42/profile" | jq .

--- Screenshot ---
[Embed screenshot of response showing PII disclosure]
[Attach video PoC if complex multi-step chain]

─────────────────────────────────────────────────────
IMPACT
─────────────────────────────────────────────────────
- CWE-639: Authorization Bypass Through User-Controlled 
  Key (Insecure Direct Object Reference)
- CVSS 8.2: An authenticated attacker can enumerate all 
  500,000+ user PII records by iterating the user ID parameter.
- Business risk: GDPR/HIPAA regulatory exposure, account 
  takeover via PII-based social engineering.

─────────────────────────────────────────────────────
RECOMMENDED REMEDIATION
─────────────────────────────────────────────────────
- Validate that the authenticated user ID matches the 
  requested resource owner before returning data.
- Use server-side session user ID (req.user.id) instead of
  accepting a user-supplied parameter.
- Implement rate limiting on the endpoint.

─────────────────────────────────────────────────────
REFERENCES
─────────────────────────────────────────────────────
- CWE-639: https://cwe.mitre.org/data/definitions/639.html
- Hacker101 IDOR: https://www.hacker101.com/
─────────────────────────────────────────────────────
```

### 4.3 Evidence Inclusion Rules
- **Screenshots:** Annotate with arrows/boxes showing the sensitive data. Include full URL bar and dev tools if possible.
- **HTTP requests:** Provide raw request/response pairs. Include a curl one-liner for triage replay.
- **Video PoC:** Required for multi-step or timing-sensitive exploits (CSRF chaining, race conditions, blind SSRF). Keep under 2 minutes; use OBS Studio or peek.
- **No sensitive data:** Redact any password/token you control with `[REDACTED]`.

### 4.4 Language & Tone Rules
- NEVER say "could," "might," "potentially," or "possibly" — use "does," "returns," "discloses."
- NEVER describe hypothetical attack scenarios — only what you demonstrated.
- NEVER include filler or preamble — start with the summary.
- Write for a triager who will read the report once and make a go/no-go decision in under 3 minutes.

> **Tip:** Read your report aloud. If it takes longer than 3 minutes, it's too long — cut ruthlessly to stay under 600 words.

## 5. Verification & Validation
- **Reproducibility test:** Follow your own steps from a clean browser/VM exactly as written. If any step is ambiguous, revise.
- **Word count check:** `wc -w report.md` must return ≤600 words (excluding the template labels).
- **7Q re-check:** Run the 7Q gate again after writing the final draft.
- **Triage simulation:** Have a peer (or LLM) review the report without additional context — if they can reproduce it, the report passes.

## 6. Impact Assessment
- A poor report (unclear, theoretical, missing PoC) → finding closed as informational or N/A.
- A well-structured report with clear PoC → finding accepted, faster bounty payout, higher reputation score.
- Repeat violations of Rule-11 (theoretical language, no PoC) → program suspension or platform ban.

## 7. Mitigation & Defense Recommendations
- **For researchers:** Maintain a local report template library; write the Steps to Reproduce before the Impact section; always include a curl command for instant replay.
- **For programs:** Provide clear submission guidelines; reward reports that follow the template with bonus multipliers; reject non-compliant reports with a standardized feedback template.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-11.1 | Never use theoretical language — avoid "could," "might," "potentially." Use present tense definitive language. |
| Rule-11.3 | Always include PoC — every submission must contain a concrete PoC (code, curl command, request/response pair, or screenshot). |
| Rule-11.9 | Under 600 words — the report body (summary + steps + impact) must not exceed 600 words. |
| Rule-11.2 | Run 7Q gate before writing — confirm scope, reproducibility, impact, evidence, and completeness before drafting. |

## 9. References
[^1]: HackerOne — "Hacker101: Writing a Good Report." https://www.hacker101.com/resources/writing-a-good-report. Accessed 2026-07-06.
[^2]: HackerOne — "Report Quality Guidelines." https://docs.hackerone.com/en/articles/8475390-report-quality-guidelines. Accessed 2026-07-06.
[^3]: Bugcrowd — "Submission Guidelines." https://docs.bugcrowd.com/submission-guidelines/. Accessed 2026-07-06.
[^4]: CWE-639 — "Authorization Bypass Through User-Controlled Key." https://cwe.mitre.org/data/definitions/639.html. Accessed 2026-07-06.
[^curl-source]: https://curl.se/
[^python-source]: https://www.python.org/
[^obs-source]: https://obsproject.com/
[^burp-source]: https://portswigger.net/burp
[^Rule-11.1]: Rule-11.1: No theoretical language — use definitive present-tense descriptions of demonstrated behavior.
[^Rule-11.3]: Rule-11.3: Every submission must include a concrete proof of concept.
[^Rule-11.9]: Rule-11.9: Report body must not exceed 600 words.
[^Rule-11.2]: Rule-11.2: The 7Q gate must be completed before writing any report.
