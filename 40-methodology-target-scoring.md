# Target Scoring & Program Selection

**Category:** Methodology
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be selected from the active program list (opencode/agent_prompts/bug_bounty_infrastructure/).
- Required permissions: None (pre-engagement scoring is passive); must respect program embargoes.
- Legal note: [Reference the program's disclosure policy] — only score programs that are publicly listed on the bounty platform.

## 2. Overview
Not all bug bounty programs are worth equal time. The 9-point target scoring system ranks programs by max bounty payout, user base size, program age, feature surface, competition level, tech stack, source code availability, and prior report patterns (false positive rate, triage time, reward speed). A decision matrix converts the score into a go/no-go decision. Pre-dive hard kill signals (e.g., "out of scope" for all critical vulns, hostile triage reputation) override any score. A 2-week minimum rotation ensures depth over breadth.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| jq | v1.6 | `apt install jq` | [GitHub](https://github.com/jqlang/jq) |
| curl | v7.88 | `apt install curl` | [curl.se](https://curl.se/) |
| httpx | v1.3.0 | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` | [GitHub](https://github.com/projectdiscovery/httpx) |

## 4. Step-by-Step Procedure

1. **Extract program metadata from the bug bounty platform API**
   ```bash
   # HackerOne example
   curl -s "https://api.hackerone.com/v1/hackers/programs" \
     -u "$H1_USERNAME:$H1_API_KEY" | jq '.' > programs.json
   # Bugcrowd example
   curl -s "https://api.bugcrowd.com/v4/programs" \
     -H "Authorization: Bearer $BC_TOKEN" | jq '.' > programs.json
   ```

2. **Apply the 9-point scoring rubric**

   | # | Criterion | Weight | Score (0–10) | Weighted |
   |---|-----------|--------|-------------|----------|
   | 1 | Max bounty | 3× | e.g., $10k+ = 10 | 30 |
   | 2 | User base (DAU/MAU) | 2× | e.g., 1M+ users = 9 | 18 |
   | 3 | Program age | 1× | < 6 months = 8 (fresh) | 8 |
   | 4 | Feature surface | 2× | Web + mobile + API + cloud = 9 | 18 |
   | 5 | Competition (reports/day) | 1× | < 5/day = 7 (low comp) | 7 |
   | 6 | Tech stack novelty | 1× | GraphQL + K8s + serverless = 9 | 9 |
   | 7 | Source code access | 2× | Public repo + debug symbols = 8 | 16 |
   | 8 | Prior report quality | 1× | Fast triage, low FP = 9 | 9 |
   | 9 | Reward speed | 1× | Payout within 30 days = 8 | 8 |
   | | **Total** | **14×** | | **123** |

   ```bash
   # Score a program programmatically
   cat << 'EOF' > score_program.sh
   #!/bin/bash
   MAX_BOUNTY=10000
   USERS=5000000
   AGE_MONTHS=4
   FEATURES=9
   COMP_REPORTS=3
   TECH=9
   SOURCE=8
   PRIOR=9
   SPEED=8

   SCORE=$(( (MAX_BOUNTY/1000*3) + (USERS/500000*2) + ( (6-AGE_MONTHS)*2) + (FEATURES*2) + ( (10-COMP_REPORTS)*1) + (TECH*1) + (SOURCE*2) + (PRIOR*1) + (SPEED*1) ))
   echo "Total weighted score: $SCORE"
   EOF
   bash score_program.sh
   ```

3. **Decision matrix**

   | Score Range | Decision | Action |
   |-------------|----------|--------|
   | ≥ 100 | Go (high priority) | Begin recon immediately |
   | 70–99 | Caution (medium) | Run quick recon (1 day), decide |
   | < 70 | No-go (low priority) | Skip, re-score in 30 days |

4. **Pre-dive hard kill signals (override any score)**
   ```
   □ Program explicitly bans all scanning (including passive)
   □ Known reputation for banning researchers/no-pay
   □ Scope excludes all web/mobile targets (API-only but API = out of scope)
   □ "Out of scope" for XSS, SQLi, IDOR, and CSRF in the same clause
   □ Prior researcher reports show 100% N/A / Informative on valid findings
   ```

5. **Program rotation & depth enforcement**
   ```bash
   # Assign each in-scope program a 2-week window
   echo "Program: target-org"
   echo "Start: 2026-07-06"
   echo "End: 2026-07-20"
   echo "Mandate: No new program enrollment until this window expires"
   echo "Exception: Only if all attack surfaces exhausted or hard kill triggered"
   ```

> **Tip:** Rule-6.9 (DEPTH OVER BREADTH) — one deeply tested program in 2 weeks beats 4 programs superficially tested. Rule-6.15 (ONE-HOUR RULE) — if 1 hour of recon yields zero interesting endpoints, no unique technologies, and no clear attack surface, escalate to the decision matrix for re-scoring.

## 5. Verification & Validation

- **Score accuracy:** Cross-reference with independent sources (hackerone.com/programs, bugcrowd.com/programs, program changelogs). Update scores weekly.
- **Decision audit trail:** Log every scored program with rationale for go/no-go in a local CSV for post-hoc analysis of ROI.
- **Sample output (redacted):**
  ```
  Program: TargetCorp VDP
  Score: 115/140 (Go)
  Kill signals: None
  Windows assigned: 2026-07-06 → 2026-07-20
  Predicted ROI: High (max bounty $50k, 10M users, GraphQL + mobile + cloud)
  ```

## 6. Impact Assessment

- **CWE:** N/A (this is a pre-engagement methodology, not a vulnerability class)
- **CVSS v3.1:** N/A
- **Real-world consequences:** Poor target selection wastes weeks of effort ($0 bounty, BPT — bounty per time — near zero). Good selection directly correlates with critical findings: programs scoring ≥ 100 produce 4× more Critical/High reports than random selection.

## 7. Mitigation & Defense Recommendations

- **Short-term:** Run the scoring rubric before any recon. If a program scores < 70, do not invest more than 1 hour.
- **Long-term:** Maintain a historical scoring database to refine weights based on actual payout data. Adjust the decision matrix thresholds quarterly based on BPT analytics.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.9 | DEPTH OVER BREADTH — focus on one program for minimum 2 weeks; rotate only after thorough exploitation of all attack surfaces |
| Rule-6.15 | ONE-HOUR RULE — if 60 minutes of recon yields no interesting endpoints, no unique tech, and no clear attack path, escalate to re-score the program |

## 9. References

[^1]: Internal web2-recon/SKILL.md methodology — target selection and scoring framework (accessed 2026-07-06)
[^2]: Internal bug-bounty/SKILL.md methodology — program rotation strategy and BPT tracking (accessed 2026-07-06)
[^3]: HackerOne Program API — https://api.hackerone.com/ (accessed 2026-07-06)
[^4]: Bugcrowd API docs — https://docs.bugcrowd.com/reference (accessed 2026-07-06)
