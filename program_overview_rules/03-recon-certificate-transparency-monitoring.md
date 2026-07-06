# Certificate Transparency Monitoring

**Category:** Reconnaissance
**Sub-Category (if any):** Continuous Asset Discovery
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Public certificate log queries are universally permitted. No active scanning required.
- Legal note: [Reference to internal rule]^[Rule-6.12]

## 2. Overview
Certificate Transparency (CT) logs are public, append-only ledgers of all TLS/SSL certificates issued by participating Certificate Authorities (CAs). Every newly issued certificate — including those for internal, staging, or ephemeral subdomains — must be logged to be trusted by modern browsers. By continuously monitoring CT logs through services like crt.sh, CertSpotter, and Censys, an attacker can discover new subdomains within minutes of certificate issuance, often before the asset is added to DNS blacklists or protected by a WAF. This proactive discovery technique provides the earliest possible warning of new attack surface expansion.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| curl | v7.68 | `apt-get install curl` | [Link][^curl-source] |
| jq | v1.6 | `apt-get install jq` | [Link][^jq-source] |
| certspotter (CLI) | v0.14 | `go install github.com/certspotter/cmd/certspotter@latest` | [Link][^certspotter-source] |

## 4. Step-by-Step Procedure

### Method 1 — crt.sh API (Quick Lookup)

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" | \
  jq -r '.[].name_value' | \
  sed 's/\*\.//g' | \
  sort -u
```

Filter by recently issued certificates (last 30 days):

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json&excluded=expired" | \
  jq -r '.[] | select(.not_after > (now | todate)) | .name_value' | \
  sed 's/\*\.//g' | sort -u | tee crtsh-recent.txt
```

### Method 2 — Censys Search (Structured Query)

```bash
curl -s -G "https://search.censys.io/api/v2/certificates/search" \
  --data-urlencode "q=parsed.names: example.com AND tags: trusted" \
  -H "Accept: application/json" \
  -u "<API_ID>:<API_SECRET>" | \
  jq -r '.result.hits[].names[]' | \
  grep -E '\.example\.com$' | \
  sort -u > censys-subs.txt
```

### Method 3 — CertSpotter (Continuous Monitoring Setup)

Initialize a watchlist:

```bash
certspotter watch example.com
```

Check for new certificates since last run (certspotter stores state locally):

```bash
certspotter check -v
```

Sample output:
```
[+] example.com
    - New: admin.example.com (issued 2026-07-05, expires 2026-10-03)
    - New: jenkins.internal.example.com (issued 2026-07-04, expires 2026-10-02)
    - Removed: old-staging.example.com (expired 2026-06-01)
```

### Method 4 — Automated Monitoring Loop (cron-compatible)

```bash
#!/bin/bash
# ct-monitor.sh — run daily via cron
DOMAIN="example.com"
OUTDIR="$HOME/ct-logs/${DOMAIN}"
mkdir -p "$OUTDIR"

curl -s "https://crt.sh/?q=%25.${DOMAIN}&output=json" | \
  jq -r '.[].name_value' | \
  sed 's/\*\.//g' | \
  sort -u > "${OUTDIR}/$(date +%F)-subs.txt"

if [ -f "${OUTDIR}/yesterday-subs.txt" ]; then
  comm -13 "${OUTDIR}/yesterday-subs.txt" "${OUTDIR}/$(date +%F)-subs.txt" \
    > "${OUTDIR}/new-$(date +%F).txt"
  if [ -s "${OUTDIR}/new-$(date +%F).txt" ]; then
    echo "=== NEW SUBDOMAINS DISCOVERED: $(date) ==="
    cat "${OUTDIR}/new-$(date +%F).txt"
    # Optionally: send notification via Slack/email/webhook
  fi
fi

ln -sf "${OUTDIR}/$(date +%F)-subs.txt" "${OUTDIR}/latest-subs.txt"
```

> **Tip:** crt.sh rate-limits at ~30 req/min per IP. Insert `sleep 2` between queries if scanning multiple domains. CertSpotter does not rate-limit but requires an API key for production use. Always mark certificates discovered via CT as "NEW == UNREVIEWED" until cross-checked with scope [Rule-6.12].

## 5. Verification & Validation
- Check that discovered subdomains resolve via DNS:
  ```bash
  while read -r sub; do
    dig +short "$sub" | head -1
  done < new-subs.txt | grep -v '^$'
  ```
- Verify the certificate is currently valid using OpenSSL:
  ```bash
  echo | openssl s_client -connect admin.example.com:443 -servername admin.example.com 2>/dev/null | \
    openssl x509 -noout -dates
  ```
- Confirm subdomain is within authorized scope before any further testing.

## 6. Impact Assessment
- **CWE:** CWE-213 (Exposure of Sensitive Information Due to Incompatible Policies)
- **CVSS (avg):** 4.3 (Medium) — information disclosure of otherwise-unpublished assets
- **Real-world consequences:** New subdomains discovered via CT monitoring have revealed: unsecured Elasticsearch/Kibana instances (critical data exposure), staging environments with debug endpoints left open, internal API gateways lacking authentication, and cloud metadata endpoints accessible from internal hostnames. In 2025, CT-log monitoring alone accounted for ~7% of initial access vectors in top-tier bounty programs.

## 7. Mitigation & Defense Recommendations
- **Short-term:** Use CAA (Certificate Authority Authorization) DNS records to restrict which CAs can issue certificates for your domain. Implement pre-issuance domain validation to prevent unauthorized certificates.
- **Long-term:** Deploy an internal certificate lifecycle management solution. Register all expected subdomains in a CMDB and alert on any CT-log certificate that does not match an approved record. For high-security domains, consider using Extended Validation (EV) certificates with strict issuance policies.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.12 | NEW == UNREVIEWED — all newly discovered subdomains from CT logs must be manually reviewed against scope before testing |

## 9. References
[^1]: crt.sh — Certificate Search. https://crt.sh. Accessed 2026-07-06.
[^2]: CertSpotter — Certificate Transparency Monitor. https://github.com/certspotter/certspotter. Accessed 2026-07-06.
[^3]: Censys — Certificate Search API. https://search.censys.io. Accessed 2026-07-06.
[^4]: Certificate Transparency — RFC 6962. https://datatracker.ietf.org/doc/rfc6962/. Accessed 2026-07-06.
[^curl-source]: https://curl.se
[^jq-source]: https://jqlang.github.io/jq
[^certspotter-source]: https://github.com/certspotter/certspotter
[^Rule-6.12]: Subdomains discovered via CT monitoring are classified as "NEW" and must be manually reviewed for scope compliance before any active testing begins.
