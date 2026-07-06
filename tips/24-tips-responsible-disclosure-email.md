# Responsible Disclosure Email Templates for Non-Platform Programs

**Category:** Tips
**Sub-Category (if any):** Disclosure
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Program must explicitly accept external security research (e.g., via security.txt, VDP page, or public bounty listing).
- Legal note: Sending disclosure emails to non-platform programs carries legal risk. Always verify the program's safe-harbor policy before contacting them. [Reference to internal rule]^[Rule-3] [Reference to internal rule]^[Rule-3.2]

## 2. Overview

Not all bug bounty programs operate through platforms like HackerOne or Bugcrowd. Many organizations run private VDPs or accept disclosures via email. Writing a clear, professional, and legally protective disclosure email is essential for getting a finding acknowledged and rewarded. Poorly written emails are often ignored, forwarded to legal (triggering a C&D), or perceived as extortion. This guide provides three templates: (1) initial vulnerability disclosure, (2) follow-up after SLA expiry, and (3) escalation to CERT/regulatory authorities. Each template includes placeholders in `[BRACKETED_TEXT]`.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| GPG (if encrypting) | v2.4+ | `sudo apt install gnupg` | [Link][^gpg-docs] |
| Mail client | Any | N/A | N/A |

*No specialized tools are required beyond an email account and optionally GPG for encrypted disclosure.*

## 4. Step-by-Step Procedure

### 4.1 Before Sending — Preparation Checklist

1. Find the security contact:
   - Check `/.well-known/security.txt` (e.g., `curl -s https://target.com/.well-known/security.txt`).
   - Check the website footer or `/security` page.
   - Search LinkedIn for "Security Team" or "InfoSec" at the target organization.
   - Verify email via MX records (do not send to random @domain addresses).

2. Confirm the program's disclosure policy:
   - Does it offer safe harbor? (If unclear, assume it does not.)
   - Does it accept submissions via email or does it require a specific platform?
   - Is there a PGP key for encrypted communication?

3. Prepare evidence:
   - Write a reproducible PoC (steps 1–5 in clear English).
   - Attach screenshots or video (anonymized — blur IPs, cookies, personal data).
   - Do NOT include exfiltrated data unless absolutely necessary.

### 4.2 Template 1: Initial Vulnerability Disclosure

**Subject:** `[Security Report] [VULNERABILITY_TYPE] in [PRODUCT/URL] — [PROGRAM_NAME]`

```
Dear [PROGRAM_NAME] Security Team,

I am a security researcher who discovered a vulnerability in
[PRODUCT_URL/ENDPOINT]. I am writing to responsibly disclose this finding
in accordance with your security policy at [POLICY_URL].

Vulnerability Summary:
- Type:    [VULNERABILITY_TYPE] (e.g., SQL Injection, XSS, IDOR)
- Target:  [AFFECTED_URL]
- Severity: [CVSS v4.0 SCORE] ([SEVERITY_LEVEL]) — Vector: [VECTOR_STRING]

Description:
[2–3 sentences describing the vulnerability in business context,
e.g., "An unauthenticated attacker can retrieve the complete user
database via a time-based SQL injection in the /api/users/search
endpoint."]

Steps to Reproduce:
1. [Step 1]
2. [Step 2]
3. [Step 3]
4. See attached [SCREENSHOT/VIDEO] demonstrating the exploit.

Impact:
[Brief impact assessment, e.g., "Full database compromise, affecting
all registered users (~[N] records)."]

Suggested Fix:
[1–2 sentence mitigation, e.g., "Use parameterized queries for the
'email' parameter in the search endpoint."]

Timeline:
- Discovery: [DATE]
- Disclosure: [TODAY'S DATE]
- Preferred disclosure deadline: [90 DAYS FROM TODAY] (per industry
  standard coordinated disclosure)

Legal Note:
This disclosure is made in good faith for security research purposes.
I request that this finding be excluded from any legal action under
your safe-harbor policy. I have not exfiltrated, stored, or shared
any data beyond what is necessary to demonstrate the vulnerability.

Please acknowledge receipt of this report within [5] business days.

Best regards,

[YOUR NAME / HANDLE]
[YOUR EMAIL]
[YOUR PGP FINGERPRINT (if applicable)]
```

### 4.3 Template 2: Follow-Up After SLA Expiry

**Use when:** The initial disclosure has not been acknowledged or remediated within the agreed SLA (typically 5 business days for acknowledgment, 90 days for fix).

**Subject:** `[FOLLOW-UP] [Security Report] [VULNERABILITY_TYPE] in [PRODUCT/URL] — Action Required`

```
Dear [PROGRAM_NAME] Security Team,

This is a follow-up to my original disclosure sent on [ORIGINAL_DATE]
regarding a [VULNERABILITY_TYPE] vulnerability in [PRODUCT_URL].

Original message: [INCLUDE_THREAD_ID_OR_FORWARD_THE_ORIGINAL_EMAIL]

Status:
- Days since initial disclosure: [N]
- SLA for acknowledgment: [N] business days (per your policy / industry standard)
- SLA for remediation: [N] days total

Requested Action:
[Choose one:]
  [ ] Please confirm receipt of this report.
  [ ] Please provide a status update on remediation efforts.
  [ ] Please indicate whether you intend to remediate or accept the risk.

If I do not receive a response within [5] business days of this
follow-up, I may consider next steps, which could include:

  - Contacting a CERT or regulatory body (e.g., CERT/CC, your local DPA)
  - Publishing a limited-disclosure advisory (without exploit code)
  - Reassigning the finding to a disclosure platform

I prefer to resolve this matter cooperatively and hope to hear from
you soon.

Best regards,

[YOUR NAME / HANDLE]
[YOUR EMAIL]
```

### 4.4 Template 3: Escalation / No-Response Notice

**Use when:** Both the initial disclosure and follow-up have been ignored beyond a reasonable timeframe (typically 30+ days with no response, or 120+ days without remediation and no communication).

**Subject:** `[ESCALATION] [Security Report] [VULNERABILITY_TYPE] — [PRODUCT NAME] — No Response`

```
Dear [PROGRAM_NAME] Security Team,

I am writing this as a final escalation notice regarding the
vulnerability I first disclosed on [ORIGINAL_DATE] and followed up
on on [FOLLOWUP_DATE].

I have received no acknowledgment or response to either message.

Given the [SEVERITY] severity of this issue and the lack of
communication, I have decided to:

  [ ] Contact [CERT_NAME] (CERT/CC / national CERT) to report
      the unpatched vulnerability.
  [ ] Publish a limited-disclosure advisory on [BLOG_PLATFORM].
      This advisory will NOT include full exploit code but will
      describe the vulnerability class and affected endpoint.
  [ ] Report the issue to [REGULATORY_BODY] (e.g., data protection
      authority) if user data is involved.

I remain available to discuss this privately if your team responds
within [5] business days. If I receive a response, I will postpone
the above actions to allow for remediation.

This will be my final email on this matter.

Best regards,

[YOUR NAME / HANDLE]
[YOUR EMAIL]
```

> **Important:** Only send Template 3 after careful consideration and preferably with legal advice. Many VDPs explicitly prohibit public disclosure. Sending an escalation notice may void safe harbor. When in doubt, consult the program's policy or a security lawyer.

### 4.5 Encryption (Optional but Recommended)

If the program publishes a PGP key:

```bash
# Import the key
gpg --keyserver keyserver.ubuntu.com --recv-keys [KEY_ID]

# Encrypt the email body and paste into your email client
gpg --armor --encrypt --recipient [KEY_ID] --output disclosure.txt.asc disclosure.txt
```

Attach the `.asc` file or paste the armored ciphertext into the email body.

> **Tip:** Always include a plaintext signature (name/handle) below the encrypted block so the recipient knows who sent it.

## 5. Verification & Validation

**Confirm the process worked:**

1. Receipt acknowledgment received within 5 business days — log the timestamp and contact name.
2. Triaged report with a severity rating matching your CVSS score.
3. Remediation committed within SLA (typically 90 days).
4. If no response after Template 2, escalate using Template 3.
5. After publication/escalation (if needed), ensure the advisory does not include PII, credentials, or full exploit PoCs.

**Sample email delivery confirmation:**

```
To: security@target.com
Subject: [Security Report] SQL Injection in /api/users — TargetCorp
Opened: 2026-07-06 14:23 UTC
Response received: 2026-07-08 09:15 UTC (within 2 business days)
Triaged as: Critical (CVSS 9.3)
Assigned to: Jane Doe (jane.doe@targetcorp.com)
```

## 6. Impact Assessment

- **CWE:** N/A (process / disclosure)
- **CVSS Estimate:** N/A
- **Real-world consequences:** A poorly worded disclosure email can be mistaken for extortion or a spam/phishing attempt, resulting in legal threats, a C&D letter, or the vulnerability being ignored. Proper templates reduce these risks substantially.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Always verify the security contact before emailing (check security.txt, WHOIS, LinkedIn).
- Never include exfiltrated data beyond what is minimally necessary to demonstrate impact.
- Send all disclosure emails from a professional-sounding email address (not an anonymous burner).

**Long-term:**
- Programs should publish a clear security.txt file with an email address and PGP key.
- Maintain a log of all disclosure attempts, including timestamps and email headers (for legal protection).
- Require acknowledgment within 48 hours as a KPI for the security team.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-3 | Engagement context: researcher must operate within the program's safe-harbor scope. |
| Rule-3.2 | Legal constraints: researcher must verify applicable laws before sending disclosure. |

## 9. References

[^1]: Bugcrowd, "Disclosure Best Practices," https://www.bugcrowd.com/resources/guides/disclosure-best-practices/, accessed 2026-07-06.
[^2]: HackerOne, "Hacker Disclosure Guidelines," https://www.hackerone.com/hacker-disclosure-guidelines, accessed 2026-07-06.
[^3]: ISO 29147:2018 — Vulnerability Disclosure, https://www.iso.org/standard/72311.html, accessed 2026-07-06.
[^4]: FIRST.org, "Guidelines for Vulnerability Disclosure," https://www.first.org/global/sigs/vulnerability-coordination/, accessed 2026-07-06.
[^gpg-docs]: https://gnupg.org/documentation/
[^Rule-3]: Internal rule: Engagement context — operate only within program scope and safe harbor.
[^Rule-3.2]: Internal rule: Legal constraints — verify applicable laws before sending any disclosure.
