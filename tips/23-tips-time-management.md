# Time Management Strategies for Multi-Program Bug Bounty Hunting

**Category:** Tips
**Sub-Category (if any):** Productivity
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Active enrollment in at least one bug bounty program.
- Legal note: Time management does not supersede legal or scope restrictions. [Reference to internal rule]^[Rule-6.14]

## 2. Overview

Bug bounty hunters often juggle multiple programs simultaneously, risking burnout, shallow coverage, and missed findings due to poor time allocation. This guide covers four core strategies: the 20-Minute Rotation Rule (switch targets every 20 minutes to maintain fresh perspective), the 5-Minute Rule (abandon dead-end targets after 5 minutes of no progress), the 45-Minute Rabbit Hole Limit (cap deep-dive sessions to prevent over-investment on a single lead), and session planning with energy management. Implementing these rules increases finding throughput by maintaining cognitive freshness and preventing fixation on low-probability leads.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Timer (any) | N/A | Built-in OS or `sudo apt install timer` | [Link][^timer-docs] |
| Notion / Obsidian | N/A | Download from official site | [Link][^notion] |
| `timetrap` (CLI) | v1.3+ | `gem install timetrap` | [Link][^timetrap] |

*Software-based tools are optional but recommended for tracking rotations.*

## 4. Step-by-Step Procedure

### 4.1 The 20-Minute Rotation Rule (Rule-6.14)

**Purpose:** Prevent cognitive fixation and maintain broad coverage across multiple programs.

**Procedure:**

1. Create a rotation list of 4–6 targets across 2–3 programs.
2. Set a timer for 20 minutes per target.
3. During each 20-minute block, perform one focused task only — recon, parameter discovery, or exploitation — never mixed.
4. When the timer rings, log your progress (2–3 bullet points), then immediately switch to the next target.
5. After cycling through all targets, take a 10-minute break before the next rotation.

**Example rotation schedule:**

| Time | Target | Focus |
|------|--------|-------|
| 09:00–09:20 | Program A — subdomain enum | Passive recon |
| 09:20–09:40 | Program B — JS endpoint extraction | Active recon |
| 09:40–10:00 | Program C — parameter fuzzing | Active testing |
| 10:00–10:10 | **Break** | — |
| 10:10–10:30 | Program A — XSS testing | Exploitation |
| 10:30–10:50 | Program B — IDOR testing | Exploitation |
| 10:50–11:10 | Program C — SQLi testing | Exploitation |

> **Tip:** If a target consistently produces zero interesting results across 3 full rotations, remove it from the rotation and replace it with a different target.

### 4.2 The 5-Minute Rule (Rule-6.5)

**Purpose:** Avoid wasting time on targets that are unlikely to yield results.

**Procedure:**

1. Before starting active testing on a subdomain, endpoint, or parameter, invest exactly 5 minutes of initial probing.
2. Set a timer for 5 minutes.
3. Actions to take in those 5 minutes:
   - Send a baseline request (e.g., `curl -v https://target.com/endpoint?param=test`).
   - Check response codes, headers, and body length.
   - Try one common payload (`'`, `"><script>`, `../../../etc/passwd`, etc.).
   - Check for WAF fingerprints (Cloudflare, Akamai, ModSecurity).
4. If no interesting signal (different response, reflected input, error message revealing internals), mark as "cold" and move on.
5. If a signal is present, escalate to a 45-minute deep-dive session.

> **Tip:** Keep a "cold targets" list. Revisit them after major updates to the target application — sometimes WAF rules change or endpoints are patched, revealing new behavior.

### 4.3 The 45-Minute Rabbit Hole Limit (Rule-6.15 / ONE-HOUR RULE)

**Purpose:** Cap deep-dive sessions to prevent over-investment in a single lead.

**Procedure:**

1. When a signal triggers (e.g., reflected input, timing difference, interesting error), start a 45-minute deep-dive timer.
2. Focus exclusively on that single lead for 45 minutes.
3. At 45 minutes, evaluate:
   - Has the lead been fully exploited (e.g., SQL injection confirmed with data exfiltration)?
   - Is the lead clearly a dead end (e.g., XSS reflection is only in a non-exploitable header)?
   - Is the lead still promising but not yet confirmed?
4. If confirmed — write a draft report immediately (5–10 minutes) before the timer expires.
5. If dead end — log the attempted vectors for future reference and drop it.
6. If still promising — extend for ONE additional 15-minute block (60 minutes total). After that, drop it regardless of potential.

> **Warning:** The 45-Minute Rabbit Hole Limit is the single most violated rule. The sunk-cost fallacy ("I've already spent 45 minutes, I can't stop now") is powerful. Obey the timer.

### 4.4 Session Planning & Energy Management

**Before each session (5 minutes of planning):**

1. Define 1–2 high-priority programs for the day.
2. Set a maximum session length (recommended: 3–4 hours).
3. Decide on one technique focus per session (e.g., "Today: subdomain takeover testing only").
4. Prepare your workspace — close Slack, email, and social media.

**Energy management rules:**

- Work in 90-minute "sprints" (two 45-minute blocks with a 10-minute break in between).
- Take a 15-minute break every 2 hours (stand, walk, hydrate).
- Stop testing when fatigue sets in — bug quality drops sharply after 4 hours.
- Never test after 10 PM or when sleep-deprived.
- Keep a "done list" (what you accomplished), not just a "to-do list."

### 4.5 Program Rotation Strategy

**Minimum 2 weeks per program (internal guideline):**

1. Select 2–3 programs at a time.
2. Dedicate at least 2 consecutive weeks to each program before dropping or rotating out.
3. On program entry, spend the first 2 days on comprehensive recon (subdomain enumeration, technology fingerprinting, JS endpoint extraction).
4. Days 3–7: Systematic vulnerability testing organized by technique (one technique per day).
5. Days 8–14: Deep-dive on promising leads, report writing, and re-testing of fixed endpoints.
6. After 2 weeks, decide: stay (if still producing findings) or rotate (if none found).
7. Revisit rotated-out programs after 4–6 weeks or after a major release announcement.

> **Tip:** Track the "last tested" date for each program. Programs that have not been tested in 60+ days should be considered "fresh" again — endpoints may have changed significantly.

## 5. Verification & Validation

**How to confirm the system is working:**

1. After 2 weeks, review your findings-per-hour rate. Target: ≥1 valid finding per 10 hours of active testing.
2. Check your rotation logs — no single target should exceed 60 minutes of consecutive testing.
3. Review the "cold targets" list — at least 30% should have been revisited after 30 days.
4. Check that no session exceeded 4 hours.

**Sample rotation log entry:**

```
Date: 2026-07-06
Session: 09:00–12:00 (3 hours)
Rotation cycle: 3 complete cycles

| Target | Task | Outcome |
|--------|------|---------|
| progA.api.com | Param discovery (20min) | Found 2 new params |
| progB.app.com | XSS testing (20min) | Cold — no reflection |
| progC.admin.com | IDOR testing (20min) | Found user ID enumeration |

Cold targets today: progB.app.com (2nd rotation, still cold)
Rabbit holes: none triggered
Findings: 1 (IDOR — progC)
```

## 6. Impact Assessment

- **CWE:** N/A (process/strategy)
- **CVSS Estimate:** N/A
- **Real-world consequences:** Without time management, hunters waste 40–60% of their active testing time on low-probability targets. Burnout is the #1 reason experienced hunters quit the field. Conversely, disciplined time management increases finding rates by 2–3x over unstructured approaches.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Install a physical (or software) timer visible at all times during testing.
- Print and post the 4 rules above your monitor.
- Start each session with a written plan — do not begin testing without one.

**Long-term:**
- Build a personal dashboard tracking hours-in vs. findings-out per program.
- Review the "cold targets" list monthly and retire targets that remain cold after 3+ months.
- Shift between program types (e.g., web → API → mobile → infrastructure) to maintain variety.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.14 | 20-MINUTE ROTATION RULE: Rotate between targets every 20 minutes. |
| Rule-6.5 | 5-MINUTE RULE: If no interesting response after 5 minutes, move on. |
| Rule-6.15 | ONE-HOUR RULE: Maximum 1 hour on a single rabbit hole before disengaging. |

## 9. References

[^1]: Internal guide, FOLLOW_ME_IM_INSTRUCTIONS.md — full time-management framework with supplementary rules 6.1–6.20.
[^2]: Notion, "Bug Bounty Dashboard Template," https://www.notion.so/templates, accessed 2026-07-06.
[^3]: timetrap — Ruby CLI Time Tracker, https://github.com/samg/timetrap, accessed 2026-07-06.
[^timer-docs]: https://linux.die.net/man/1/timer
[^timetrap]: https://github.com/samg/timetrap
[^notion]: https://www.notion.so
[^Rule-6.14]: Internal rule: 20-Minute Rotation Rule — rotate target every 20 minutes.
[^Rule-6.5]: Internal rule: 5-Minute Rule — abandon targets with no signal after 5 minutes.
[^Rule-6.15]: Internal rule: One-Hour Rule — maximum 1 hour on a rabbit hole.
