# GitHub Dorking for Bug Bounty

**Category:** Reconnaissance
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Public GitHub data only; no private repo access; no automated cloning without authorization.
- Legal note: [Reference the program's disclosure policy] — GitHub dorking is passive OSINT on public data but must never target private repos.

## 2. Overview
GitHub dorking leverages GitHub's advanced search syntax to uncover secrets, internal URLs, misconfigurations, and sensitive data committed to public repositories by target organizations. Common findings include hardcoded cloud IAM keys (AWS/Azure/GCP), OAuth tokens, Slack webhooks, internal `.env` files, employee credentials, and database connection strings. This is often the fastest path to a Critical or High severity finding.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| gh (GitHub CLI) | v2.30.0 | `apt install gh` / `brew install gh` | [GitHub CLI docs](https://cli.github.com/) |
| GitDorker | latest | `git clone https://github.com/obheda12/GitDorker.git && cd GitDorker && pip install -r requirements.txt` | [GitHub](https://github.com/obheda12/GitDorker) |
| trufflehog | v3.60.0 | `pip install trufflehog` | [GitHub](https://github.com/trufflesecurity/trufflehog) |
| jq | v1.6 | `apt install jq` | [GitHub](https://github.com/jqlang/jq) |

## 4. Step-by-Step Procedure

1. **Authenticate GitHub CLI and verify access**
   ```bash
   gh auth login
   gh repo list target-org --limit 10  # confirm org name
   ```

2. **Manual GitHub dorking — advanced search syntax (web UI)**
   ```
   # Search within target-org for secrets
   org:target-org api_key
   org:target-org "-----BEGIN RSA PRIVATE KEY-----"
   org:target-org "password" filename:.env
   org:target-org filename:.npmrc _auth
   org:target-org "aws_access_key_id" OR "aws_secret_access_key"
   org:target-org "slack_token" OR "xoxb-" OR "xoxp-"
   ```

3. **CLI-based dorking with gh**
   ```bash
   # Search for exposed .env files
   gh search code "filename:.env" --owner target-org --json repository,path,url

   # Search for AWS keys
   gh search code "AKIA[0-9A-Z]{16}" --owner target-org --json repository,path,url

   # Search for OAuth tokens
   gh search code "ghp_[A-Za-z0-9]{36}" --owner target-org --json repository,path,url

   # Search for internal URLs
   gh search code "target-internal.com" --owner target-org --json repository,path,url
   ```

4. **Automated dorking with GitDorker**
   ```bash
   # Using pre-built dork list
   python3 GitDorker/GitDorker.py -q target-org -tf token.txt \
     -d GitDorker/Dorks/alldorksv3 \
     -o gitdorker_results.txt
   ```

5. **Deep scan discovered repos with trufflehog**
   ```bash
   # Clone public repos and scan
   gh repo list target-org --limit 50 --json nameWithOwner --jq '.[].nameWithOwner' \
     | xargs -I {} gh repo clone {} -- --depth 1
   trufflehog filesystem --only-verified target-org*/ --json | tee verified_secrets.json
   ```

6. **Keyhacks verification for common cloud secrets**
   ```bash
   # For each discovered AWS key
   aws sts get-caller-identity --aws-access-key-id AKIA*** --aws-secret-access-key ***
   # For discovered Slack tokens
   curl -s "https://slack.com/api/auth.test?token=xoxp-***&pretty=1"
   ```

> **Tip:** Always use `--only-verified` with trufflehog to reduce noise. Focus on org-owned repos first, then forks. Many leaked secrets are in deleted commits — use `trufflehog git` with `--since-commit` for deep history scanning.

## 5. Verification & Validation

- **Credential verification:** For each secret, attempt a benign authenticated request. Document the exact scope of access (e.g., "the AWS key has S3 read access to 12 buckets").
- **.env / config leaks:** Check if leaked credentials are still valid. Many orgs rotate keys but leave stale entries in repos.
- **Sample output (redacted):**
  ```
  Repository: target-org/infrastructure
  Path: config/production.env
  Secret: DB_PASSWORD=***REDACTED***
  Verified: PostgreSQL connection successful — database "target_prod" accessible
  ```

## 6. Impact Assessment

- **CWE:** CWE-312 (Cleartext Storage of Sensitive Information), CWE-200 (Information Exposure), CWE-798 (Use of Hard-coded Credentials)
- **CVSS v3.1:** 8.6–9.8 (High–Critical) — cloud IAM keys typically yield 9.8 (network adjacent → network, no privileges required, no interaction)
- **Real-world consequences:** Cloud account takeover, database breach, Slack workspace compromise, CI/CD pipeline injection

## 7. Mitigation & Defense Recommendations

- **Short-term:** Rotate all exposed keys immediately; revoke OAuth tokens; purge secrets from git history with `git filter-branch` or `bfg-repo-cleaner`.
- **Long-term:** Implement pre-commit hooks (trufflehog, git-secrets); use secret scanning alerts (GitHub Advanced Security); enforce branch protection rules blocking secret commits.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-7.17 | CREDENTIAL LEAKS require exploitation proof — verify every discovered secret against the live service; reports without verification will be rejected |
| Rule-3.2 | Legal verification — confirm the target org/program explicitly permits GitHub OSINT; some programs restrict third-party code scanning |

## 9. References

[^1]: obheda12/GitDorker — https://github.com/obheda12/GitDorker (accessed 2026-07-06)
[^2]: GitHub Search Docs — https://docs.github.com/en/search-github (accessed 2026-07-06)
[^3]: streaak/keyhacks — https://github.com/streaak/keyhacks (accessed 2026-07-06)
[^4]: trufflesecurity/trufflehog — https://github.com/trufflesecurity/trufflehog (accessed 2026-07-06)
[^5]: GitHub CLI — https://cli.github.com/manual/ (accessed 2026-07-06)
[^6]: BFG Repo-Cleaner — https://rtyley.github.io/bfg-repo-cleaner/ (accessed 2026-07-06)
