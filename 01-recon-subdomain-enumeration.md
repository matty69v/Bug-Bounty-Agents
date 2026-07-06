# Subdomain Enumeration — Passive & Active Pipeline

**Category:** Reconnaissance
**Sub-Category (if any):** Asset Discovery
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Passive DNS enumeration is permitted; active resolution and probing require explicit authorization.
- Legal note: [Reference to internal rule]^[Rule-2.1]

## 2. Overview
Subdomain enumeration maps the external attack surface of a target organization by discovering DNS names associated with its root domains. A comprehensive pipeline combines passive collection (public datasets, certificate logs, search engines) with active resolution (live host verification) and HTTP probing (service fingerprinting, tech detection). This technique routinely uncovers forgotten staging environments, internal apps exposed externally, and legacy endpoints that are often less hardened than production systems. Proper chaining of tools reduces false positives from ~60% (raw passive results) to under 10% (verified, probed endpoints).

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| subfinder | v2.6.0 | `go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` | [Link][^subfinder-source] |
| amass | v4.2.0 | `go install -v github.com/owasp-amass/amass/v4/...@master` | [Link][^amass-source] |
| assetfinder | v0.1.1 | `go install github.com/tomnomnom/assetfinder@latest` | [Link][^assetfinder-source] |
| dnsx | v1.1.6 | `go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest` | [Link][^dnsx-source] |
| httpx | v1.3.5 | `go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest` | [Link][^httpx-source] |

## 4. Step-by-Step Procedure

### Phase 1 — Passive Subdomain Collection

1. **Run subfinder** (multiple sources):
   ```bash
   subfinder -d example.com -all -o subfinder.txt
   ```

2. **Run amass** (passive mode, fast):
   ```bash
   amass enum -passive -d example.com -o amass.txt
   ```

3. **Run assetfinder** (crtsh, ThreatCrowd, etc.):
   ```bash
   assetfinder --subs-only example.com >> assetfinder.txt
   ```

4. **Query crt.sh directly** (certificate transparency):
   ```bash
   curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u > crtsh.txt
   ```

5. **Query Project Chaos** (PD dataset):
   ```bash
   curl -s "https://chaos.projectdiscovery.io/api/v1/dns/example.com" -H "Authorization: <API-KEY>" | jq -r '.subdomains[]' 2>/dev/null | sort -u > chaos.txt
   ```

### Phase 2 — Aggregation & Deduplication

```bash
cat subfinder.txt amass.txt assetfinder.txt crtsh.txt chaos.txt 2>/dev/null | sort -u > all-subs.txt
```

### Phase 3 — DNS Resolution (Active)

```bash
dnsx -l all-subs.txt -a -aaaa -cname -ns -mx -soa -resp -o resolved.txt
```

> **Tip:** Use `-silent` for machine-readable output. Add `-retry 3` for transient failures. The 5-minute rule [Rule-6.5] applies: if a tool hangs beyond 5 minutes, kill and proceed.

### Phase 4 — HTTP Probing & Tech Detection

```bash
httpx -l resolved.txt -status-code -title -tech-detect -content-type -web-server -ports 80,443,8080,8443 -o live.txt
```

Sample output:
```
https://admin.example.com [200] [Admin Panel] [nginx/1.20.1] [React] [https://admin.example.com]
https://api.example.com [401] [Unauthorized] [cloudflare] [] [https://api.example.com]
```

> **Tip:** Pipe through `httpx -probe` first to skip non-responsive hosts, then re-run with full flags for speed.

## 5. Verification & Validation
- **Manual spot-check:** Resolve 10 random subdomains with `dig` and compare to `resolved.txt`.
- **HTTP probe duplicates:** Run `sort -t, -k1 -u` on the httpx CSV output to verify no duplicates.
- **False-positive audit:** Cross-reference `resolved.txt` against scope — discard any domain outside the wildcard scope. [Rule-5.4]
- **Sample verification:**
  ```bash
  dig +short A admin.example.com
  # Should match resolved IP from dnsx output
  ```

## 6. Impact Assessment
- **CWE:** CWE-213 (Exposure of Sensitive Information), CWE-200 (Information Exposure)
- **CVSS (avg):** 5.3 (Medium) — Information disclosure via expanded attack surface
- **Real-world consequences:** Staging/admin panels discovered → credential brute-force → lateral movement. GKE/AWS metadata endpoints exposed via internal subdomains have led to cloud compromise in >40% of top-10 bug-bounty programs.

## 7. Mitigation & Defense Recommendations
- **Short-term:** Remove unused DNS records; implement wildcard exclusion for internal hostnames; restrict certificate transparency log issuance to authorized CAs.
- **Long-term:** Deploy a canonical DNS naming convention with strict governance; use CAA records to restrict certificate issuance; implement continuous attack surface monitoring to detect unexpected subdomains within minutes.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-2.1 | READ FULL SCOPE FIRST — never run outside authorized targets |
| Rule-5.4 | CHECK SCOPE EXPLICITLY — filter results against scope before reporting |
| Rule-6.5 | 5-minute rule — kill hanging tools after 5 minutes |

## 9. References
[^1]: Subfinder Documentation. ProjectDiscovery. https://docs.projectdiscovery.io/tools/subfinder. Accessed 2026-07-06.
[^2]: Amass User Guide. OWASP. https://github.com/owasp-amass/amass. Accessed 2026-07-06.
[^3]: crt.sh Certificate Search. https://crt.sh. Accessed 2026-07-06.
[^4]: Chaos Dataset. ProjectDiscovery. https://chaos.projectdiscovery.io. Accessed 2026-07-06.
[^5]: dnsx Documentation. ProjectDiscovery. https://docs.projectdiscovery.io/tools/dnsx. Accessed 2026-07-06.
[^6]: httpx Documentation. ProjectDiscovery. https://docs.projectdiscovery.io/tools/httpx. Accessed 2026-07-06.
[^subfinder-source]: https://github.com/projectdiscovery/subfinder
[^amass-source]: https://github.com/owasp-amass/amass
[^assetfinder-source]: https://github.com/tomnomnom/assetfinder
[^dnsx-source]: https://github.com/projectdiscovery/dnsx
[^httpx-source]: https://github.com/projectdiscovery/httpx
[^Rule-2.1]: Read the full scope document before executing any tool.
[^Rule-5.4]: Explicitly check every result against the authorized scope before reporting.
[^Rule-6.5]: If a tool run exceeds 5 minutes, kill it and proceed; do not wait indefinitely.
