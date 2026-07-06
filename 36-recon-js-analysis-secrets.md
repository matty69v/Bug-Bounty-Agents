# JavaScript Analysis & Secret Scanning

**Category:** Reconnaissance
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Passive recon allowed; automated scanning must respect robots.txt and rate limits.
- Legal note: [Reference the program's disclosure policy]

## 2. Overview
Modern web applications ship hefty JavaScript bundles containing API routes, internal endpoints, hardcoded secrets, and business logic. This procedure systematically downloads JS assets, runs automated secret detectors (jsluice, SecretFinder, trufflehog), extracts hidden endpoints, and performs GitHub dorking for leaked credentials tied to the target domain. Impact ranges from privilege escalation (exposed admin routes) to full account takeover (hardcoded API keys).

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| jsluice | v0.5.0 | `go install github.com/BishopFox/jsluice/cmd/jsluice@latest` | [GitHub](https://github.com/BishopFox/jsluice) |
| LinkFinder | v2.0 | `git clone https://github.com/GerbenJavado/LinkFinder.git && cd LinkFinder && pip install -r requirements.txt` | [GitHub](https://github.com/GerbenJavado/LinkFinder) |
| SecretFinder | latest | `git clone https://github.com/m4ll0k/SecretFinder.git && cd SecretFinder && pip install -r requirements.txt` | [GitHub](https://github.com/m4ll0k/SecretFinder) |
| trufflehog | v3.60.0 | `pip install trufflehog` or `brew install trufflehog` | [GitHub](https://github.com/trufflesecurity/trufflehog) |
| httpx | v1.3.0 | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` | [GitHub](https://github.com/projectdiscovery/httpx) |
| subjs | latest | `go install github.com/lc/subjs@latest` | [GitHub](https://github.com/lc/subjs) |
| jq | v1.6 | `apt install jq` | [GitHub](https://github.com/jqlang/jq) |
| gau | v1.2.0 | `go install github.com/lc/gau/v2/cmd/gau@latest` | [GitHub](https://github.com/lc/gau) |

## 4. Step-by-Step Procedure

1. **Enumerate JS endpoints from Wayback & known URLs**
   ```bash
   gau --subs target.com | grep "\.js$" | sort -u > js_urls.txt
   ```

2. **Download all JS files and extract endpoints with LinkFinder**
   ```bash
   mkdir -p js_files
   while read url; do
     wget -q "$url" -P js_files/ 2>/dev/null
   done < js_urls.txt
   python3 LinkFinder/linkfinder.py -i js_files/ -o cli > endpoints.txt
   ```

3. **Run jsluice for hardcoded secrets and routes**
   ```bash
   cat js_urls.txt | jsluice secrets --json 2>/dev/null | jq '.' > jsluice_secrets.json
   cat js_urls.txt | jsluice urls --json 2>/dev/null | jq '.' > jsluice_routes.json
   ```

4. **Run SecretFinder for API keys and sensitive tokens**
   ```bash
   python3 SecretFinder/SecretFinder.py -i js_urls.txt -o cli | tee secretfinder_output.txt
   ```

5. **Scan JS files with trufflehog (verified secrets only)**
   ```bash
   trufflehog filesystem --only-verified js_files/ --json 2>/dev/null | jq '.' > trufflehog_verified.json
   ```

6. **Extract inline hardcoded secrets with grep**
   ```bash
   grep -rniE '(api[_-]?key|secret|token|password|auth|bearer|aws_access_key|sk-[A-Za-z0-9]{20,})' js_files/ \
     | grep -viE '(node_modules|\.test\.|example|placeholder)' > grep_secrets.txt
   ```

7. **GitHub dorking for domain-specific secrets**
   ```bash
   # Search org repos for target.com secrets
   gh search code "target.com api_key" --owner target-org --json repository,path,textMatches
   ```

> **Tip:** Many false positives in minified JS — always verify secrets by testing against the live API. Use `jq` to filter verified-only results from trufflehog. Rate-limit gau to avoid IP blocks.

## 5. Verification & Validation

- **Secret verification:** Test extracted API keys with a benign `curl` request against the relevant endpoint. Confirm access with a 200 response vs. 401.
- **Endpoint discovery:** Probe extracted routes with `httpx -path /discovered/route -sc -td` to find unauthenticated access or info leaks.
- **Sample output (redacted):**
  ```json
  {
    "url": "https://target.com/assets/app.abcd1234.js",
    "secrets": [
      {
        "type": "Stripe API Key",
        "value": "sk_live_***REDACTED***",
        "verified": true
      }
    ]
  }
  ```

## 6. Impact Assessment

- **CWE:** CWE-312 (Cleartext Storage of Sensitive Information), CWE-798 (Use of Hard-coded Credentials)
- **CVSS v3.1:** 7.5–9.8 (High–Critical) depending on secret scope (e.g., Stripe key → financial loss, AWS IAM key → cloud compromise)
- **Real-world consequences:** Account takeover, data exfiltration, cloud resource hijacking, financial fraud

## 7. Mitigation & Defense Recommendations

- **Short-term:** Rotate any exposed credentials immediately; invalidate leaked API keys; scan repos with pre-commit hooks (e.g., trufflehog pre-commit).
- **Long-term:** Implement secret management via vault solutions (HashiCorp Vault, AWS Secrets Manager); enforce client-side secret-free architecture; add SAST scanning into CI/CD with fail-on-secret rules.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-7.17 | CREDENTIAL LEAKS require exploitation proof — verify that found credentials work against the live service before reporting |
| Rule-6.18 | MOBILE — JS analysis also applies to mobile webviews and React Native bundles; extract bundle from APK with `react-native-decompiler` |

## 9. References

[^1]: BishopFox/jsluice — https://github.com/BishopFox/jsluice (accessed 2026-07-06)
[^2]: GerbenJavado/LinkFinder — https://github.com/GerbenJavado/LinkFinder (accessed 2026-07-06)
[^3]: m4ll0k/SecretFinder — https://github.com/m4ll0k/SecretFinder (accessed 2026-07-06)
[^4]: trufflesecurity/trufflehog — https://github.com/trufflesecurity/trufflehog (accessed 2026-07-06)
[^5]: lc/subjs — https://github.com/lc/subjs (accessed 2026-07-06)
[^6]: GitDorker — https://github.com/obheda12/GitDorker (accessed 2026-07-06)
[^7]: Gau — https://github.com/lc/gau (accessed 2026-07-06)
