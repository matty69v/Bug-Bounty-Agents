# MANIFEST — Bug Bounty Instruction Pack (Reorganized)

**Generated:** 2026-07-06  
**Last restructured:** 2026-07-06  
**Total files:** ~352 (53 generated + 43 agents + 70 extracted + 188+ bug reports)  
**Author:** Autonomous Bug-Bounty Agent

---

## Repository Structure

```
/ (root — original repo files)
├── AGENTS.md              Original agent index (kept at root)
├── README.md / LICENSE / CHANGELOG / CONTRIBUTING / SECURITY
├── install.sh
├── MANIFEST.md            This file
├── audit-log.txt          Generation audit trail
│
├── agents/                42 BBH agent prompts (moved from root)
├── tricks/                8 exploitation technique instruction files
├── templates/             15 reporting/template instruction files + original templates/
├── tests_rules/           21 testing methodology & rules instruction files
├── program_overview_rules/ 9 recon, scope & program compliance files
├── tips/                  4 best-practice instruction files
├── extracted/             ~70 reference files from BugHunter toolkit
├── bug-bounty-reports/    188+ real-world bug bounty report examples
├── .github/               GitHub templates & workflows
├── templates/             Original agent prompt templates
└── examples/              Original agent prompt examples
```

---

## Instruction Files by Folder

### `tricks/` — Exploitation Techniques (8 files)
| File | Summary |
|------|---------|
| `04-webapp-ssrf-bypass-techniques.md` | SSRF detection and bypass including IP encoding, protocol smuggling, cloud metadata, and DNS rebinding |
| `05-webapp-reflected-xss-payload-library.md` | Reflected XSS payloads organized by context with CSP bypass techniques and polyglot payloads |
| `06-webapp-dom-based-xss-testing.md` | DOM-based XSS testing covering sources, sinks, postMessage listeners, and DOM Invader usage |
| `26-webapp-ssti-testing.md` | Server-Side Template Injection detection and exploitation across 7+ template engines |
| `27-webapp-xxe-injection.md` | XML External Entity injection including classic, blind OOB, and SVG/DOCX-based attacks |
| `28-webapp-csrf-race-conditions.md` | CSRF detection and race condition testing with Turbo Intruder single-packet attack |
| `29-webapp-file-upload-rce.md` | File upload bypass techniques leading to RCE via extension tricks, magic bytes, and .htaccess |
| `30-webapp-cors-misconfiguration.md` | CORS misconfiguration testing with origin reflection, wildcards, and exfil PoC |

### `templates/` — Reporting Templates, Setup & Attacker-Mindset Guides (15 + original)
| File | Summary |
|------|---------|
| `20-reporting-poc-report-writing.md` | Bug bounty report writing with full template, evidence rules, and pre-submit checklist |
| `21-reporting-cvss-v4-calculation.md` | CVSS v4.0 calculation guide covering new metrics, vector format, and score examples |
| `22-tools-bounty-toolkit-setup.md` | Complete bug bounty toolkit setup script for Go tools, Python tools, and wordlists |
| `41-attacker-jwt-forge-ato.md` | JWT algorithm confusion → forged tokens → full account takeover, CVSS 9.1 |
| `42-attacker-oauth-redirect-ato.md` | OAuth redirect URI manipulation → auth code interception → SSO bypass, CVSS 9.3 |
| `43-attacker-mass-assignment-privesc.md` | Mass assignment & prototype pollution → privilege escalation, CVSS 8.8 |
| `44-attacker-nosql-injection-auth-bypass.md` | NoSQL injection via `$ne`, `$regex`, `$gt` → auth bypass → data extraction, CVSS 9.8 |
| `45-attacker-bizlogic-pricing-manipulation.md` | Business logic abuse: negative quantities, coupon race, refund overflow → financial loss |
| `46-attacker-2fa-bypass-chain-ato.md` | 2FA bypass via response manipulation, race conditions, OAuth linking → ATO, CVSS 9.1 |
| `47-attacker-cache-poisoning-xss.md` | Web cache poisoning via unkeyed headers → persistent XSS to every visitor, CVSS 8.2 |
| `48-attacker-request-smuggling-waf-bypass.md` | CL.TE/TE.CL smuggling → WAF bypass, cache poisoning, ATO, CVSS 9.1 |
| `49-attacker-idor-chaining-admin.md` | IDOR chaining: UUID enumeration → parameter mining → admin access, CVSS 8.6 |
| `50-attacker-subdomain-takeover-cloud-account.md` | DNS CNAME takeover → cloud account compromise via metadata, CVSS 8.1 |
| `51-attacker-supply-chain-dependency-confusion.md` | Dependency confusion: register missing private packages → CI/CD RCE, CVSS 9.8 |
| `52-attacker-low-to-critical-chain-builder.md` | Chain builder: combine 3+ low/med findings into critical severity, CVSS 10.0 |
| *(plus original `templates/` directory with agent prompt templates)* |

### `tests_rules/` — Testing Methodology, Rules & Validation (21 files)
| File | Summary |
|------|---------|
| `07-webapp-sqli-union-based.md` | Union-based SQL injection with column enumeration, database fingerprinting, and data extraction |
| `08-webapp-sqli-blind-boolean-based.md` | Blind boolean-based SQL injection with conditional response analysis and binary search extraction |
| `09-api-graphql-introspection-abuse.md` | GraphQL introspection, schema extraction, alias-based IDOR, batching DoS, and auth bypass |
| `10-api-rest-parameter-pollution.md` | HTTP parameter pollution for REST APIs including duplicate parameters and WAF bypass |
| `11-cloud-aws-iam-policy-misconfiguration.md` | AWS IAM misconfiguration hunting including over-permissive policies, AssumeRole, privesc |
| `12-cloud-gcp-service-account-exposure.md` | GCP service account key exposure, metadata server abuse, and bucket enumeration |
| `13-cloud-azure-rbac-over-grant.md` | Azure RBAC over-privilege detection, Managed Identity abuse, and Key Vault enumeration |
| `14-mobile-android-in-app-debugging.md` | Android app security testing via APK decompilation, Frida, and SSL pinning bypass |
| `15-mobile-ios-binary-static-analysis.md` | iOS binary analysis including IPA extraction, Mach-O inspection, and class-dump |
| `16-network-smb-null-session-enumeration.md` | SMB null session enumeration via rpcclient, enum4linux, and Impacket |
| `17-network-tls-downgrade-attacks.md` | TLS security testing with testssl.sh, protocol downgrade detection, and cipher strength |
| `18-iot-firmware-extraction-uart.md` | IoT firmware extraction via UART including pin identification, binwalk, and filesystem analysis |
| `19-iot-insecure-default-credentials.md` | Testing for insecure default credentials on IoT devices using common databases |
| `31-infra-docker-kubernetes-security.md` | Docker/K8s container escape, RBAC enumeration, and pod security assessment |
| `32-infra-active-directory-enumeration.md` | Active Directory enumeration, kerberoasting, AS-REP roasting, and ACL abuse |
| `33-infra-cicd-pipeline-attacks.md` | CI/CD pipeline security testing including GitHub Actions injection and OIDC abuse |
| `34-llm-prompt-injection-redteam.md` | LLM/GenAI red teaming covering prompt injection, RAG poisoning, and tool abuse |
| `35-web3-smart-contract-audit.md` | Smart contract audit methodology with 10 bug classes and Foundry PoC template |
| `39-methodology-ab-signal-chaining.md` | A→B→C bug chaining methodology with cluster hunt protocol and known chain patterns |
| `FOLLOW_ME_IM_INSTRUCTIONS.md` | Master 1198-line rules consolidation: 5-phase methodology, 7-Question Gate, CVSS scoring, credential pipeline |
| `RULES_TO_WRITE_THE_REPORT.md` | Structured report writing rules with severity classification and evidence requirements |

### `program_overview_rules/` — Recon, Scope & Program Compliance (9 files)
| File | Summary |
|------|---------|
| `01-recon-subdomain-enumeration.md` | Passive subdomain enumeration via subfinder, amass, assetfinder, crt.sh, Chaos API |
| `02-recon-passive-os-fingerprinting.md` | Passive OS fingerprinting via TTL analysis, HTTP headers, whatweb, Wappalyzer |
| `03-recon-certificate-transparency-monitoring.md` | Certificate transparency log monitoring via crt.sh, Censys, CertSpotter |
| `36-recon-js-analysis-secrets.md` | JavaScript bundle analysis, secret scanning, and hidden API endpoint discovery |
| `37-recon-github-dorking.md` | GitHub dorking for secrets, exposed configs, and internal tool discovery |
| `38-recon-port-scanning-strategies.md` | Port scanning methodology covering wide/deep approaches and service mapping |
| `40-methodology-target-scoring.md` | Target scoring system, program selection, and time investment decision framework |
| `RESPECT_SCOPE.md` | Strict scope compliance, HackerOne alias usage, custom headers, rate limits, legal guardrails |
| `_scope-guard.md` | Shared scope enforcement block (from original BBH agents) |

### `tips/` — Best Practices & Advice (4 files)
| File | Summary |
|------|---------|
| `23-tips-time-management.md` | Time management strategies including rotation rules, rabbit hole limits, and session planning |
| `24-tips-responsible-disclosure-email.md` | Responsible disclosure email templates for initial contact, follow-up, and escalation |
| `25-tips-handling-duplicate-findings.md` | Strategies for handling duplicate findings professionally with rebuttal templates |
| `CLAUDE.md` | Claude-specific operational instructions and constraints

---

## Extracted Reference Content (from BugHunter toolkit)

All files below live under `extracted/opencode-bug-bounty-extracted/`.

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

**Grand total: ~352 files across 6 instruction folders + agents/ + extracted/ + bug-bounty-reports/**
