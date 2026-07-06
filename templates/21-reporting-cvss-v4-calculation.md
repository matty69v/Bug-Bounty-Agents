# CVSS v4.0 Calculation Guide for Bug Bounty Reports

**Category:** Reporting
**Sub-Category (if any):** Severity Scoring
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Full authorization to test and report findings.
- Legal note: Always verify the program accepts CVSS v4.0 scoring; some programs still use v3.1. [Reference to internal rule]^[Rule-11.4]

## 2. Overview

CVSS v4.0 (released November 2023) introduces significant changes from v3.1. Key differences include: removal of the Scope metric, splitting User Interaction into three categories (None/Passive/Active), adding Attack Requirements (AT), replacing the Impact sub-score with separate Confidentiality/Integrity/Availability metrics for both Vulnerable System (VC/VI/VA) and Subsequent System (SC/SI/SA), and a completely revised formula. The base score now ranges from 0.0 to 10.0. Understanding these differences is critical for accurate severity placement, as v4.0 typically produces different scores than v3.1 for the same vulnerability. Bug bounty programs increasingly require v4.0 for new submissions.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| FIRST CVSS v4.0 Calculator | N/A (web) | https://www.first.org/cvss/calculator/4.0 | [Link][^first-calc] |
| NVD CVSS v4.0 Calculator | N/A (web) | https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator | [Link][^nvd-calc] |
| CVSS v4.0 Specification Document | N/A | https://www.first.org/cvss/v4-0/ | [Link][^first-spec] |

## 4. Step-by-Step Procedure

### 4.1 Understanding the CVSS v4.0 Vector String Format

The base vector string format is:

```
CVSS:4.0/AV:[N|A|L|P]/AC:[L|H]/AT:[N|P]/PR:[N|L|H]/UI:[N|P|A]/VC:[H|L|N]/VI:[H|L|N]/VA:[H|L|N]/SC:[H|L|N]/SI:[H|L|N]/SA:[H|L|N]
```

**Metric Changes from v3.1:**

| Metric | v3.1 | v4.0 | Change |
|--------|------|------|--------|
| Attack Vector (AV) | N/A/L/P | N/A/L/P | Unchanged |
| Attack Complexity (AC) | L/H | L/H | Renamed from "Complexity" |
| Attack Requirements (AT) | — | N/P | **New** — None/Present |
| Privileges Required (PR) | N/L/H | N/L/H | Unchanged |
| User Interaction (UI) | N/R | N/P/A | **Split** — None/Passive/Active |
| Scope (S) | C/U | — | **Removed** |
| Confidentiality (C) | H/L/N | — | **Split** into VC/SC |
| Integrity (I) | H/L/N | — | **Split** into VI/SI |
| Availability (A) | H/L/N | — | **Split** into VA/SA |
| Vulnerable System Impact | — | VC/VI/VA | **New** — C/I/A of vulnerable system |
| Subsequent System Impact | — | SC/SI/SA | **New** — C/I/A of subsequent system |

### 4.2 Scoring Common Bug Classes

#### Cross-Site Scripting (Reflected XSS)

Reflected XSS requires user interaction (clicking a link) and does not require privileges.

```
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:L/VA:N/SC:L/SI:L/SA:N
```

- **Score:** ~5.1 (Medium)
- **Rationale:** User interaction is Active (user must click), impact is limited to the user's session in both vulnerable and subsequent systems.

#### SQL Injection (Unauthenticated)

Unauthenticated SQL injection with full database compromise.

```
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H
```

- **Score:** ~9.3 (Critical)
- **Rationale:** No privileges required, no user interaction, no attack requirements. Full impact on vulnerable system. Subsequent system impact also high.

#### Stored XSS (Authenticated Admin)

```
CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:L/VI:L/VA:N/SC:H/SI:H/SA:N
```

- **Score:** ~5.9 (Medium)
- **Rationale:** Low privileges required, Passive user interaction (admin views the stored payload). Vulnerable system impact is low, but subsequent system impact is high (all users who view the admin's page).

#### Server-Side Request Forgery (SSRF) with Cloud Metadata Access

```
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N
```

- **Score:** ~7.1 (High)
- **Rationale:** No privileges or interaction, Attack Requirements None. High confidentiality impact on vulnerable system (cloud metadata contains credentials). No integrity or availability impact.

#### Remote Code Execution (Pre-Auth)

```
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N
```

- **Score:** ~9.3 (Critical)
- **Rationale:** Maximum CVSS v4.0 without subsequent system impact. Full compromise of vulnerable system; subsequent system impact is None.

### 4.3 Using the FIRST CVSS v4.0 Calculator

1. Navigate to https://www.first.org/cvss/calculator/4.0
2. Use the dropdown selectors for each metric:
   - **AV:** Choose based on attack path (Network for remote, Adjacent for local network, Local for local access, Physical for physical access).
   - **AC:** Low if no special conditions; High if the attacker must evade mitigations or exploit timing windows.
   - **AT:** None if no special deployment/configuration is required; Present if the target must have non-default configurations or specific conditions.
   - **PR:** None, Low, or High based on the privileges an attacker needs before exploitation.
   - **UI:** None if no user action required; Passive if the user only needs to perform normal actions (e.g., view a page); Active if the user must perform a deliberate action (e.g., click a link).
   - **VC/VI/VA:** Impact on the vulnerable system (the component containing the vulnerability).
   - **SC/SI/SA:** Impact on subsequent systems (other components/systems affected by the vulnerability).
3. Read the resulting severity score and vector string.
4. Copy the vector string (e.g., `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`) into your report.
5. Click "Save Vector" or screenshot the result for attachment.

> **Tip:** Always include the full vector string in your report — the score alone is insufficient. Triagers must be able to verify each metric.

### 4.4 Key Differences from CVSS v3.1 Scoring

| Aspect | v3.1 | v4.0 | Impact on Scoring |
|--------|------|------|-------------------|
| Scope | Separate metric | Removed; replaced by SC/SI/SA | More granular subsequent-system impact |
| User Interaction | None/Required | None/Passive/Active | Passive interaction now scores lower than Active |
| Attack Requirements | Not present | None/Present | Conditions like "requires uncommon config" reduce score |
| Impact Sub-score | Single C/I/A per scope | VC/VI/VA + SC/SI/SA | Requires more detailed analysis |
| Environmental metrics | Modified Base | Supplemental (option groups) | Simplified optional scoring |
| CVSS 4.0 vs 3.1 comparison | Different scale | Different scale | Scores are NOT directly comparable |

> **Warning:** A "Critical" in v3.1 (9.0–10.0) does not map directly to any v4.0 range. Always re-score from scratch in v4.0; never convert v3.1 scores.

## 5. Verification & Validation

**Verification checklist:**

1. Confirm every metric is justified by factual evidence in the report.
2. Re-read the CVSS v4.0 specification for any edge cases in your vulnerability class.
3. Test the vector in both FIRST and NVD calculators — scores should match.
4. Validate that SC/SI/SA metrics only reflect impact on systems other than the vulnerable component.

**Sample output for an SSRF finding:**

```
Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N
Base Score: 7.1 (High)
Severity: High
Vector String: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N
```

## 6. Impact Assessment

- **CWE:** N/A (CWE is orthogonal to CVSS scoring methodology)
- **CVSS v4.0 Estimate:** 0.0–10.0 depending on vulnerability class
- **Real-world consequences:** Inflated or deflated scores lead to incorrect prioritization by triage teams, delayed remediation, or slashed bounty payouts. Using v4.0 metrics incorrectly (e.g., setting AT:N when the exploit requires a seldom-used feature) undermines report credibility.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Always justify every metric with one sentence in the report body.
- Use the official FIRST calculator; self-calculated vectors with manual math are error-prone.
- Reference the CVSS v4.0 user guide for ambiguous cases.

**Long-term:**
- Programs should update their bounty guidelines to specify whether v3.1, v4.0, or both are accepted.
- Maintain a local CVSS v4.0 cheat sheet with typical vectors for each bug class.
- Automate CVSS v4.0 vector generation where possible via PoC analysis.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-11.4 | CVSS score must match actual impact — no inflation or deflation. |
| Rule-11.D.19 | Every metric in the CVSS vector must be justified by factual evidence. |

## 9. References

[^1]: FIRST.org, "CVSS v4.0 Specification Document," https://www.first.org/cvss/v4-0/, accessed 2026-07-06.
[^2]: FIRST.org, "CVSS v4.0 Calculator," https://www.first.org/cvss/calculator/4.0, accessed 2026-07-06.
[^3]: NVD, "CVSS v4.0 Calculator," https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator, accessed 2026-07-06.
[^first-calc]: https://www.first.org/cvss/calculator/4.0
[^nvd-calc]: https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator
[^first-spec]: https://www.first.org/cvss/v4-0/
[^Rule-11.4]: Internal rule: CVSS must match actual impact; no artificial inflation or deflation.
[^Rule-11.D.19]: Internal rule: Every CVSS metric must be justified by factual evidence from testing.
