# MANIFEST — Bug Bounty Instruction Pack

**Generated:** 2026-07-06  
**Total files:** 40  
**Author:** Autonomous Bug-Bounty Agent  

---

| # | File Name | Category | Summary |
|---|-----------|----------|---------|
| 01 | `01-recon-subdomain-enumeration.md` | Recon | Passive subdomain enumeration via subfinder, amass, assetfinder, crt.sh, Chaos API, with DNS resolution and HTTP probing |
| 02 | `02-recon-passive-os-fingerprinting.md` | Recon | Passive OS fingerprinting via TTL analysis, HTTP headers, whatweb, and Wappalyzer technology detection |
| 03 | `03-recon-certificate-transparency-monitoring.md` | Recon | Certificate transparency log monitoring via crt.sh, Censys, CertSpotter with continuous cron setup |
| 04 | `04-webapp-ssrf-bypass-techniques.md` | Web-App | SSRF detection and bypass including IP encoding, protocol smuggling, cloud metadata, and DNS rebinding |
| 05 | `05-webapp-reflected-xss-payload-library.md` | Web-App | Reflected XSS payloads organized by context with CSP bypass techniques and polyglot payloads |
| 06 | `06-webapp-dom-based-xss-testing.md` | Web-App | DOM-based XSS testing covering sources, sinks, postMessage listeners, and DOM Invader usage |
| 07 | `07-webapp-sqli-union-based.md` | Web-App | Union-based SQL injection with column enumeration, database fingerprinting, and data extraction |
| 08 | `08-webapp-sqli-blind-boolean-based.md` | Web-App | Blind boolean-based SQL injection with conditional response analysis and binary search extraction |
| 09 | `09-api-graphql-introspection-abuse.md` | API | GraphQL introspection, schema extraction, alias-based IDOR, batching DoS, and auth bypass |
| 10 | `10-api-rest-parameter-pollution.md` | API | HTTP parameter pollution for REST APIs including duplicate parameters and WAF bypass techniques |
| 11 | `11-cloud-aws-iam-policy-misconfiguration.md` | Cloud | AWS IAM misconfiguration hunting including over-permissive policies, AssumeRole, and privilege escalation |
| 12 | `12-cloud-gcp-service-account-exposure.md` | Cloud | GCP service account key exposure, metadata server abuse, and bucket enumeration |
| 13 | `13-cloud-azure-rbac-over-grant.md` | Cloud | Azure RBAC over-privilege detection, Managed Identity abuse, and Key Vault enumeration |
| 14 | `14-mobile-android-in-app-debugging.md` | Mobile | Android app security testing via APK decompilation, Frida, and SSL pinning bypass |
| 15 | `15-mobile-ios-binary-static-analysis.md` | Mobile | iOS binary analysis including IPA extraction, Mach-O inspection, and class-dump reverse engineering |
| 16 | `16-network-smb-null-session-enumeration.md` | Network | SMB null session enumeration via rpcclient, enum4linux, and Impacket |
| 17 | `17-network-tls-downgrade-attacks.md` | Network | TLS security testing with testssl.sh, protocol downgrade detection, and cipher strength analysis |
| 18 | `18-iot-firmware-extraction-uart.md` | IoT | IoT firmware extraction via UART including pin identification, binwalk, and filesystem analysis |
| 19 | `19-iot-insecure-default-credentials.md` | IoT | Testing for insecure default credentials on IoT devices using common databases and automated tools |
| 20 | `20-reporting-poc-report-writing.md` | Reporting | Bug bounty report writing with full template, evidence rules, and pre-submit checklist |
| 21 | `21-reporting-cvss-v4-calculation.md` | Reporting | CVSS v4.0 calculation guide covering new metrics, vector format, and score examples |
| 22 | `22-tools-bounty-toolkit-setup.md` | Tools | Complete bug bounty toolkit setup script for Go tools, Python tools, and wordlists |
| 23 | `23-tips-time-management.md` | Tips | Time management strategies including rotation rules, rabbit hole limits, and session planning |
| 24 | `24-tips-responsible-disclosure-email.md` | Tips | Responsible disclosure email templates for initial contact, follow-up, and escalation |
| 25 | `25-tips-handling-duplicate-findings.md` | Tips | Strategies for handling duplicate findings professionally with rebuttal templates |
| 26 | `26-webapp-ssti-testing.md` | Web-App | Server-Side Template Injection detection and exploitation across 7+ template engines |
| 27 | `27-webapp-xxe-injection.md` | Web-App | XML External Entity injection including classic, blind OOB, and SVG/DOCX-based attacks |
| 28 | `28-webapp-csrf-race-conditions.md` | Web-App | CSRF detection and race condition testing with Turbo Intruder single-packet attack |
| 29 | `29-webapp-file-upload-rce.md` | Web-App | File upload bypass techniques leading to RCE via extension tricks, magic bytes, and .htaccess |
| 30 | `30-webapp-cors-misconfiguration.md` | Web-App | CORS misconfiguration testing with origin reflection, wildcards, and exfil PoC |
| 31 | `31-infra-docker-kubernetes-security.md` | Infrastructure | Docker/K8s container escape, RBAC enumeration, and pod security assessment |
| 32 | `32-infra-active-directory-enumeration.md` | Infrastructure | Active Directory enumeration, kerberoasting, AS-REP roasting, and ACL abuse |
| 33 | `33-infra-cicd-pipeline-attacks.md` | Infrastructure | CI/CD pipeline security testing including GitHub Actions injection and OIDC abuse |
| 34 | `34-llm-prompt-injection-redteam.md` | Infrastructure | LLM/GenAI red teaming covering prompt injection, RAG poisoning, and tool abuse |
| 35 | `35-web3-smart-contract-audit.md` | Infrastructure | Smart contract audit methodology with 10 bug classes and Foundry PoC template |
| 36 | `36-recon-js-analysis-secrets.md` | Recon | JavaScript bundle analysis, secret scanning, and hidden API endpoint discovery |
| 37 | `37-recon-github-dorking.md` | Recon | GitHub dorking for secrets, exposed configs, and internal tool discovery |
| 38 | `38-recon-port-scanning-strategies.md` | Recon | Port scanning methodology covering wide/deep approaches and service mapping |
| 39 | `39-methodology-ab-signal-chaining.md` | Methodology | A→B→C bug chaining methodology with cluster hunt protocol and known chain patterns |
| 40 | `40-methodology-target-scoring.md` | Methodology | Target scoring system, program selection, and time investment decision framework |
| 41 | `RESPECT_SCOPE.md` | Meta | Strict scope compliance, HackerOne alias usage, custom headers, rate limits, and legal guardrails |

---

## Extracted Content from opencode-bug-bounty/toolkit/

The following files were extracted from the BugHunter toolkit and copied into subdirectories under `opencode-bug-bounty-extracted/`.

### docs/ (7 files)

| File | Summary |
|------|---------|
| `advanced-techniques.md` | Advanced exploitation techniques beyond basic vuln classes |
| `auth-sessions.md` | Session handling, authentication flows, token management |
| `auth.example.json` | Example auth configuration file |
| `payloads.md` | Payload library by vuln class and context |
| `smart-contract-audit.md` | Smart contract audit methodology supplement |
| `TODOS.md` | Toolkit development roadmap and future features |
| `TUTORIAL.md` | Step-by-step toolkit usage tutorial |

### agents/ (10 files)

| File | Summary |
|------|---------|
| `README.md` | Agent system overview and architecture |
| `autopilot.md` | Automated full-hunt pipeline orchestration |
| `chain-builder.md` | Vulnerability chaining methodology |
| `credential-hunter.md` | Credential harvesting and attack pipeline |
| `recon-agent.md` | Reconnaissance automation instructions |
| `recon-ranker.md` | Target prioritization and ranking methodology |
| `report-writer.md` | Report generation and formatting |
| `token-auditor.md` | Access token security audit methodology |
| `validator.md` | Finding validation and triage methodology |
| `web3-auditor.md` | Smart contract and DeFi audit instructions |

### skills/ (15 files)

| File | Summary |
|------|---------|
| `bb-methodology-SKILL.md` | General bug bounty hunting methodology |
| `bug-bounty-SKILL.md` | Core bug bounty assistant agent |
| `cicd-security-SKILL.md` | CI/CD pipeline security methodology |
| `credential-attack-SKILL.md` | Credential testing and spray methodology |
| `graphql-audit-SKILL.md` | GraphQL API security audit |
| `meme-coin-audit-SKILL.md` | Meme coin / low-cap token audit |
| `mobile-pentest-SKILL.md` | Mobile application pentest methodology |
| `report-writing-SKILL.md` | Professional security report writing |
| `security-arsenal-METHODOLOGY_CHEATSHEET.md` | Methodology quick-reference cheatsheet |
| `security-arsenal-REFERENCES.md` | Tool references and resource list |
| `security-arsenal-SKILL.md` | Security arsenal tool orchestration |
| `triage-validation-SKILL.md` | Finding triage and validation workflow |
| `web2-recon-SKILL.md` | Web recon methodology skill |
| `web2-vuln-classes-SKILL.md` | Web vulnerability class coverage |
| `web3-audit-SKILL.md` | Web3 audit methodology skill |

### rules/ (3 files)

| File | Summary |
|------|---------|
| `README.md` | Rules system overview |
| `hunting.md` | Core hunting rules and heuristics |
| `reporting.md` | Reporting rules and quality gates |

### web3/ (15 files — Full audit curriculum)

| File | Summary |
|------|---------|
| `00-START-HERE.md` | Web3 audit learning path entry point |
| `01-foundation.md` | Smart contract fundamentals for auditors |
| `02-bug-classes.md` | 10+ smart contract vulnerability classes |
| `03-grep-arsenal.md` | Solidity grep-based code review patterns |
| `04-poc-and-foundry.md` | Foundry PoC template and best practices |
| `05-triage-report-examples.md` | Triage and report examples with CVSS |
| `06-methodology-research.md` | Research methodology for DeFi audits |
| `07-case-study-role-misconfiguration.md` | Real-world role misconfiguration case study |
| `08-ai-tools.md` | AI-assisted smart contract auditing |
| `09-live-hunt-zksync.md` | Live hunt on zkSync deployment |
| `10-meme-coin-bugs.md` | Meme coin specific vulnerability patterns |
| `11-solana-token-audit.md` | Solana token program audit methodology |
| `12-dex-lp-attacks.md` | DEX liquidity pool attack vectors |
| `36-solidity-audit-mcp.md` | MCP integration for Solidity audit |
| `README.md` | Web3 curriculum overview and index |

### toolkit-meta/ (7 files)

| File | Summary |
|------|---------|
| `AGENTS.md` | Agent index with controlled vocab, phases, risk tiers |
| `CHANGELOG.md` | Toolkit version history |
| `FAQ.md` | Frequently asked questions |
| `OPENCODE.md` | OpenCode integration instructions |
| `SKILL.md` | Toolkit skill definition |
| `SKILLS2.md` | Secondary skill definitions |
| `TERMS.md` | Terms of use and legal disclaimers |

### recon-reports/ (8 files — Real-world recon examples)

| File |
|------|
| `8x8-recon_report.md` |
| `agoda.com-recon_report.md` |
| `agoda.com-crawling-crawled_urls.txt` |
| `agoda.com-crawling-crawler.py` |
| `alsco.com-recon_report.md` |
| `bumba.global-recon_report.md` |
| `bumba.global-audit-execution_log.md` |

### wordlists/ (2 files)

| File | Summary |
|------|---------|
| `README.md` | Wordlist usage guide |
| `REFERENCES.md` | Wordlist sources and references |

### tools/ (3 files — Tool-level documentation)

| File | Summary |
|------|---------|
| `toolkit-README.md` | BugHunter toolkit overview and setup |
| `scripts-README.md` | Automation scripts documentation |
| `stack-detector-README.md` | Technology stack detection tool |

---

**Grand total: 41 generated instruction files + ~70 extracted reference files**
