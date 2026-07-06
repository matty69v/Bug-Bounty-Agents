# TLS Downgrade & Protocol Security Testing

**Category:** Network Security Assessment
**Sub-Category (if any):** Cryptographic Protocol Testing
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Authorization to perform passive/active TLS testing; permission to run testssl.sh or similar scanning tools.
- Legal note: [Reference to internal rule]^[Rule-10]

## 2. Overview
TLS downgrade attacks exploit servers that accept outdated protocol versions (SSLv2, SSLv3, TLS 1.0, TLS 1.1) or weak cipher suites, enabling attackers to force the connection to use a weaker, exploitable encryption mode. Vulnerabilities such as POODLE (SSLv3), BEAST (TLS 1.0), CRIME (compression), and Heartbleed (OpenSSL) remain exploitable on misconfigured or legacy servers. Testing enforces that only TLS 1.2+ with strong ciphers is accepted. This procedure uses `testssl.sh` for comprehensive assessment.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| testssl.sh | v3.2 | `git clone https://github.com/drwetter/testssl.sh.git` | [Link][^testssl-source] |
| openssl | v3.0 | `apt install openssl` | [Link][^openssl-source] |
| nmap | v7.94 | `apt install nmap` | [Link][^nmap-source] |
| curl | v8.0 | `apt install curl` | [Link][^curl-source] |

## 4. Step-by-Step Procedure

### 4.1 Full TLS Scan with testssl.sh
```bash
./testssl.sh --full <target>:<port>
```

> **Tip:** Use `--html` or `--json` flags for machine-readable output. For scanning multiple hosts, pipe from a file: `./testssl.sh --file targets.txt --html`.

### 4.2 Protocol Version Negotiation Check
```bash
# Test specific protocol versions
./testssl.sh --protocols <target>:443
```
Look for lines indicating supported/downgraded protocols. Any version below TLS 1.2 is a finding.

### 4.3 Cipher Suite Strength Check
```bash
./testssl.sh --ciphers <target>:443
```
Weak ciphers to flag: RC4, DES, 3DES, export-grade (40/56-bit), NULL, anonymous (ADH/AECDH), CBC-mode ciphers without TLS 1.2.

### 4.4 Individual Vulnerability Checks
```bash
# Heartbleed
./testssl.sh --heartbleed <target>:443

# POODLE (SSLv3)
./testssl.sh --poodle <target>:443

# BEAST
./testssl.sh --beast <target>:443

# CRIME (TLS compression)
./testssl.sh --crime <target>:443

# LOGJAM (DH export)
./testssl.sh --logjam <target>:443

# FREAK (RSA export)
./testssl.sh --freak <target>:443
```

### 4.5 Manual OpenSSL Checks
```bash
# TLS 1.3 check
openssl s_client -connect <target>:443 -tls1_3 < /dev/null

# TLS 1.2 check
openssl s_client -connect <target>:443 -tls1_2 < /dev/null

# Force SSLv3 (if accepted, finding)
openssl s_client -connect <target>:443 -ssl3 < /dev/null

# Weak cipher (e.g., RC4)
openssl s_client -connect <target>:443 -cipher RC4 < /dev/null
```

### 4.6 TLS 1.3 Enforcement Verification
```bash
# Check if server negotiates only TLS 1.3+
./testssl.sh --tls13 <target>:443

# Attempt downgrade to TLS 1.2
openssl s_client -connect <target>:443 -tls1_2
```
If TLS 1.2 succeeds and the server should enforce TLS 1.3, this is a configuration gap.

> **Tip:** Always run testssl.sh with `--parallel` mode for large-scale assessments. For stealth, use `--quiet --warnings off`.

## 5. Verification & Validation
- **Vulnerability confirmed:** testssl.sh reports a finding with a non-green color (orange/red) and provides a CVE reference.
- **Downgrade attack verified:** OpenSSL connects successfully when forced to a deprecated protocol or weak cipher that the server should reject.
- **False positive check:** Cross-reference testssl.sh results with SSLLabs analysis and manual OpenSSL commands.

Sample testssl.sh output for a vulnerable server:
```
 SSLv2       NOT offered (ok)
 SSLv3       offered (NOT ok)  -- POODBLE vulnerability
 TLS 1       offered (NOT ok)
 TLS 1.1     offered (NOT ok)
 TLS 1.2     offered (ok)
 TLS 1.3     offered (ok)
---
 BEAST       NOT vulnerable (no TLS1 RC4 ciphers)
 POODLE      VULNERABLE (SSLv3)
 LOGJAM      VULNERABLE (DH 1024-bit)
```

## 6. Impact Assessment
- **CWE-327:** Use of a Broken or Risky Cryptographic Algorithm (CWE-327)
- **CWE-757:** Selection of Less-Secure Algorithm During Negotiation (CWE-757)
- **CVSS v3.1 (POODLE):** 5.9 (AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N) — Medium; but factoring missing HSTS, insecure cookie transmission, etc., can escalate impact.
- **Real-world consequences:** Session hijacking (BEAST); plaintext recovery (POODLE, CRIME); private key exposure (Heartbleed); man-in-the-middle downgrade to export-grade cryptography (FREAK, LOGJAM).

## 7. Mitigation & Defense Recommendations
- **Short-term:** Disable SSLv2, SSLv3, TLS 1.0, and TLS 1.1 on the server; remove weak and export-grade ciphers; disable TLS compression.
- **Long-term:** Enforce TLS 1.3 as the minimum; use strong cipher suites only (e.g., TLS_AES_256_GCM_SHA384); implement HSTS with preload; deploy certificate transparency monitoring; regular automated scanning with testssl.sh in CI/CD.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-10 | NEVER SUBMIT: SSL weak ciphers or missing headers alone — always chain for impact. Isolated cipher findings are informational unless combined with a demonstrated attack. |

## 9. References
[^1]: testssl.sh — "testssl.sh: Testing TLS/SSL encryption." GitHub. https://github.com/drwetter/testssl.sh. Accessed 2026-07-06.
[^2]: OWASP — "TLS Security Cheat Sheet." https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html. Accessed 2026-07-06.
[^3]: Qualys SSL Labs — "SSL Server Test." https://www.ssllabs.com/ssltest/. Accessed 2026-07-06.
[^4]: CVE-2014-3566 (POODLE) — MITRE. https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-3566. Accessed 2026-07-06.
[^5]: CVE-2014-0160 (Heartbleed) — MITRE. https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-0160. Accessed 2026-07-06.
[^testssl-source]: https://github.com/drwetter/testssl.sh
[^openssl-source]: https://www.openssl.org/
[^nmap-source]: https://nmap.org/
[^curl-source]: https://curl.se/
[^Rule-10]: Rule-10: NEVER SUBMIT isolated SSL findings without demonstrated exploit chaining for impact.
