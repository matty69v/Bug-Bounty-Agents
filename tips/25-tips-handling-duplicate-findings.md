# Handling Duplicate Findings — Professional Strategies

**Category:** Tips
**Sub-Category (if any):** Triage & Communication
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Active membership on the platform or direct relationship with the program.
- Legal note: Disputing a duplicate determination must be done professionally. Never harass triagers or program staff. [Reference to internal rule]^[Rule-4] [Reference to internal rule]^[Rule-5]

## 2. Overview

Duplicate findings are the most common reason for rejected bug bounty reports — industry estimates suggest 30–50% of all submissions are marked as duplicates. Handling duplicates professionally is critical for maintaining a good reputation with triagers and maximizing earnings. This guide covers: de-duplication strategies during research, researching prior reports to identify likely duplicates, escalating cases where a "duplicate" is actually a different vulnerability, responding to triager duplicate determinations with evidence, and building relationships with programs to recover value from true duplicates (e.g., through bonus programs or hall of fame credits).

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Browser | Any | N/A | N/A |
| grep/rg | Any | System default | N/A |

*No specialized tools are required — platform search interfaces and manual analysis are the primary tools.*

## 4. Step-by-Step Procedure

### 4.1 De-Duplication Strategies During Research

Before submitting a finding, proactively check if it is likely a duplicate:

**A. Platform Search (5 minutes)**

1. Search the program's disclosure page for keywords related to your finding:
   - Vulnerability class (e.g., "SQL injection", "XSS", "IDOR").
   - Specific endpoint (e.g., `/api/users`, `/admin/settings`).
   - Parameter name (e.g., `user_id`, `email`).
   - Affected technology (e.g., "Apache Struts", "Spring Boot").

2. Use platform-specific search syntax:
   - HackerOne: `program:PROGRAM_NAME keyword`, filter by "Disclosed" reports.
   - Bugcrowd: Search the public disclosure feed.
   - Intigriti: Check the hall of fame / disclosed reports.

3. Check the program's "Known Issues" or "Won't Fix" list.

**B. Manual Validation (10 minutes)**

4. Check if your PoC triggers a different code path than similar known issues:
   - Same endpoint, different parameter.
   - Same vulnerability class, different input vector (e.g., JSON body vs. query string).
   - Same root cause, different impact (e.g., info leak vs. data modification).

5. If you find a disclosed report that looks identical, carefully compare:
   - Affected component / version.
   - Attack vector (authenticated vs. unauthenticated).
   - Impact (read-only vs. write access).
   - Remediation status (fixed vs. accepted-risk).

**C. Cross-Reference with Program Activity**

6. Check the program's recent changelogs, release notes, or commit messages:
   - "Fixed security issue" — likely a previously reported finding.
   - "Updated input validation" — may indicate your finding was already known.
   - "Security hardening release" — multiple findings may have been addressed.

> **Tip:** If you find a disclosed report that partially overlaps but is not identical, note the specific differences. You will use these in your submission to argue it is a distinct finding.

### 4.2 Researching Prior Reports (After Receiving "Duplicate" Mark)

When a triager marks your report as a duplicate, your first reaction should be to research the referenced original report.

**Procedure:**

1. Request the original report ID or reference: "Could you please share the original report ID so I can understand how this overlaps?"
2. If the original report is disclosed (public), read it thoroughly and compare:
   - **Root cause:** Same code path or different?
   - **Attack vector:** Same technique or different?
   - **Impact:** Same scope or broader/narrower?
   - **Affected component:** Same version/endpoint or different?

3. Create a comparison table:

| Aspect | Original Report | My Report | Overlap? |
|--------|----------------|-----------|----------|
| Endpoint | `/api/v1/users` | `/api/v2/users` | Partial |
| Parameter | `id` (integer) | `uuid` (string) | Different |
| Vulnerability | SQLi (error-based) | SQLi (blind time-based) | Same class, different technique |
| Auth required | Unauthenticated | Authenticated (admin) | Different |
| Impact | DB user enumeration | Full table dump | Different severity |

4. If the overlap is real (same root cause, same impact) — accept the duplicate gracefully.
5. If the overlap is only superficial — prepare a professional rebuttal (see Section 4.4).

### 4.3 Escalating Duplicate Findings That Are Actually Different

**When to escalate:**
- The original report describes a different vulnerability class (e.g., XSS vs. SQLi).
- The original report affects a different version/build of the application.
- The original report was marked as "informative" or "N/A" and never paid.
- The original report's fix was incomplete — your finding bypasses the previous fix.

**Procedure:**

1. Write a concise, evidence-based rebuttal (see Section 4.4 template).
2. Send it to the triager via the platform's comment system.
3. If the triager upholds the duplicate determination, ask for a second opinion from the program manager:
   - "I understand the initial determination. Could a program manager or lead triager please review the comparison table I provided? I believe these are distinct findings based on [DIFFERENT_ENDPOINT/DIFFERENT_TECHNIQUE/DIFFERENT_IMPACT]."
4. If still rejected, request mediation:
   - HackerOne: Disputes team (internal).
   - Bugcrowd: Mediation with a senior triager.
   - Private program: Email the program's security lead directly.

> **Warning:** Only escalate when you are confident the findings are genuinely different. False escalation burns goodwill with triagers and programs. A general rule: if you would be embarrassed to show the comparison to a peer, do not escalate.

### 4.4 Responding to Triager "Duplicate" Determinations — Template

**Use this template when you believe the duplicate determination is incorrect.**

```
Hi [TRIAGER_NAME],

Thank you for reviewing my report and for the prompt triage.

I reviewed the original report #[ORIGINAL_REPORT_ID] as referenced in
the duplicate mark. After careful comparison, I believe my finding is
distinct because:

1. Different [endpoint/parameter/vector]:
   - Original: [ORIGINAL_TECHNICAL_DETAILS]
   - Mine:     [MY_TECHNICAL_DETAILS]

2. Different impact:
   - Original: [ORIGINAL_IMPACT]
   - Mine:     [MY_IMPACT]

3. Different root cause:
   - Original: [ORIGINAL_ROOT_CAUSE]
   - Mine:     [MY_ROOT_CAUSE]
   [Add more rows as needed]

I have attached a comparison table and a reproduction video showing
that my finding works independently of the original issue.

Could you please re-evaluate? If you still consider it a duplicate,
I would appreciate understanding the specific overlap so I can
improve my future research.

Thank you for your time.
```

**After receiving the response:**

- If the triager explains the overlap convincingly: `"Thank you for the explanation. I understand the overlap now. I'll work on differentiating my findings more carefully in the future."`
- If the triager upholds the duplicate without explanation: `"I appreciate the review. If possible, could you share the original report ID so I can study it and avoid similar overlaps?"`

### 4.5 Building Program Relationships

**Even duplicate findings have value if handled well.**

**Strategies for converting duplicates into program goodwill:**

1. **Thank the triager for the quick response** — even if it is a duplicate. Triagers remember polite researchers.
2. **Offer to help reproduce or verify other reports** — "Since my technique overlaps with the original, I am happy to assist in verifying the fix if needed."
3. **Ask for hall of fame credit** — "Even though this was a duplicate, I'd appreciate hall of fame acknowledgment if that is something the program offers for duplicates."
4. **Request a "duplicate bounty" if the program offers it** — Some programs (e.g., Google, Microsoft) offer reduced bounties for duplicates submitted within a grace period. Ask politely; do not demand.
5. **Use the experience to refine your research** — Study the original report's techniques. If the original researcher found the same issue with a different approach, learn their methodology.
6. **Track duplicates in a personal database** — Record the program, endpoint, vulnerability class, and the original report ID. This prevents re-submitting the same duplicate in the future.

**Sample follow-up message after a duplicate determination:**

```
Hi [TRIAGER_NAME],

Thank you for the quick triage. I understand this was a duplicate
of #[ORIGINAL_ID]. I've noted the overlap and will adjust my
research approach accordingly.

If the program offers hall of fame credits for duplicates, I would
appreciate being included. Otherwise, I look forward to submitting
more findings in the future.

Keep up the great work on the security team!

Best,
[YOUR_HANDLE]
```

## 5. Verification & Validation

**Checklist for handling a duplicate determination:**

1. [ ] Requested the original report ID (if not provided).
2. [ ] Created a comparison table between original and my finding.
3. [ ] Determined whether the overlap is real or superficial.
4. [ ] If real: Accepted gracefully, thanked triager, requested hall of fame credit.
5. [ ] If not real: Sent professional rebuttal with evidence.
6. [ ] If rebuttal rejected: Requested program manager review (not escalated to public).
7. [ ] Updated personal database with the duplicate report ID.

**Sample comparison table (for rebuttal):**

| Criterion | Original (#12345) | My Report (#12367) | Verdict |
|-----------|------------------|--------------------|---------|
| Endpoint | `GET /api/users?page=X` | `POST /api/users/search` | Different |
| Parameter | `page` (integer) | `query` (JSON body) | Different |
| Vuln class | SQLi (error-based) | NoSQLi (blind) | Different |
| Auth | None | Bearer token required | Different |
| Impact | DB version disclosure | Full user data extraction | Different |
| Root cause | Missing input sanitization in SQL query | Unsanitized JSON object in MongoDB query | Different |

## 6. Impact Assessment

- **CWE:** N/A (process / communication)
- **CVSS Estimate:** N/A
- **Real-world consequences:** Poorly handled duplicate disputes damage researcher-program relationships, reduce future bounty eligibility, and in extreme cases lead to platform bans. Conversely, well-handled duplicates build trust and may lead to private program invitations, higher bounties, and triage priority.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Always search the program's disclosure feed before submitting (5-minute rule).
- Never dispute a duplicate without a written comparison table.
- Be polite — triagers handle hundreds of reports and remember rude researchers.

**Long-term:**
- Programs should publish a public disclosure feed (or at minimum report titles) to help researchers de-duplicate before submission.
- Build a personal cross-reference database of all submitted findings per program.
- Develop specialized expertise in 1–2 vulnerability classes where you can reliably identify novel variants that are harder to duplicate.
- Establish relationships with program managers — if they know your work, they may give you the benefit of the doubt on borderline duplicate determinations.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-4 | Deduplication Gate: Researchers must check for duplicates before submitting. |
| Rule-5 | Program scope verification: Researchers must verify the finding is within scope before disputing duplicate determinations. |

## 9. References

[^1]: HackerOne, "Hacker Community Guidelines," https://www.hackerone.com/hacker-community-guidelines, accessed 2026-07-06.
[^2]: Bugcrowd, "Handling Duplicates — Researcher Guide," https://www.bugcrowd.com/resources/guides/duplicate-reports/, accessed 2026-07-06.
[^3]: HackerOne, "Disclosed Reports Search," https://hackerone.com/hacktivity, accessed 2026-07-06.
[^4]: HackerOne, "How to Deal with Duplicates," https://docs.hackerone.com/hackers/duplicates.html, accessed 2026-07-06.
[^Rule-4]: Internal rule: Deduplication Gate — researchers must check the program's disclosure history before submitting.
[^Rule-5]: Internal rule: Program scope verification — verify the finding is in scope before disputing a duplicate mark.
