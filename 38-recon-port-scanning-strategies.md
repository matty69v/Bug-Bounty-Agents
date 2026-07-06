# Port Scanning Strategies

**Category:** Reconnaissance
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Port scanning permitted (check program rules — some explicitly forbid it); rate-limit to < 100 packets/sec.
- Legal note: [Reference the program's scanning policy] — aggressive scanning may trigger WAF blocks or legal action.

## 2. Overview
Port scanning is the backbone of network recon: discovering live hosts, open ports, and running services. This methodology uses a two-phase approach: a wide scan (top 1000 ports with naabu) for speed, followed by a deep scan (full 65535 with rustscan) for completeness. Service version detection with nmap scripts enables port-to-vulnerability mapping — Redis on :6379, Elasticsearch on :9200, MongoDB on :27017, PostgreSQL on :5432, and other high-value targets.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| naabu | v2.2.0 | `go install github.com/projectdiscovery/naabu/v2/cmd/naabu@latest` | [GitHub](https://github.com/projectdiscovery/naabu) |
| rustscan | v2.2.3 | `cargo install rustscan` or `docker pull rustscan/rustscan:latest` | [GitHub](https://github.com/RustScan/RustScan) |
| nmap | v7.94 | `apt install nmap` | [nmap.org](https://nmap.org/) |
| httpx | v1.3.0 | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` | [GitHub](https://github.com/projectdiscovery/httpx) |
| jq | v1.6 | `apt install jq` | [GitHub](https://github.com/jqlang/jq) |

## 4. Step-by-Step Procedure

1. **Wide scan — naabu top 1000 ports across all subdomains**
   ```bash
   # Phase 1: discover live hosts and common ports
   naabu -list subdomains.txt -top-ports 1000 -rate 1000 -c 50 -o naabu_wide.txt -json
   cat naabu_wide.txt | jq -r '[.host, .port] | @tsv' > host_port_wide.tsv
   ```

2. **Deep scan — rustscan full 65535 on live hosts only**
   ```bash
   # Extract unique live hosts from wide scan
   cat naabu_wide.txt | jq -r '.host' | sort -u > live_hosts.txt
   # Full port scan on each live host
   rustscan -a live_hosts.txt --range 1-65535 -b 1500 --timeout 2000 \
     -- -sV -A -T4 2>/dev/null | tee rustscan_deep.txt
   ```

3. **Service version detection and NSE scripts**
   ```bash
   # Targeted nmap for discovered services
   nmap -sV -sC -p $(paste -sd, host_port_wide.tsv | awk -F'\t' '{print $2}') \
     -iL live_hosts.txt -oA nmap_service_scan
   # NSE vulnerability scripts (safe only)
   nmap --script safe -p $(paste -sd, port_list.txt) -iL live_hosts.txt -oA nmap_nse
   ```

4. **Banner grabbing for quick fingerprinting**
   ```bash
   # Using nc for common ports
   while IFS=$'\t' read -r host port; do
     timeout 3 bash -c "echo '' | nc -w 2 $host $port" 2>/dev/null
   done < host_port_wide.tsv | tee banners.txt
   ```

5. **Port-to-vulnerability mapping**
   ```bash
   # High-value port detections
   grep -E ':(6379|9200|27017|5432|3306|1433|8080|8443|22|3389|5900)' host_port_wide.tsv \
     > high_value_ports.txt
   ```

6. **HTTP service probing**
   ```bash
   cat host_port_wide.tsv | awk -F'\t' '{print "https://"$1":"$2}' \
     | httpx -sc -td -title -fr -o httpx_results.txt
   ```

> **Tip:** The 5-minute rule (Rule-6.5) — abandon hosts that show no response within 5 minutes of scanning. Reserve full 65535 scans only for programs with generous rate limits. Always use `--exclude-cdn` with naabu to avoid false positives from CDN IPs.

## 5. Verification & Validation

- **Service confirmation:** Cross-reference naabu/rustscan/nmap results — a port open in all three is confirmed. Use `curl -v` / `nc -v` for manual verification.
- **Vulnerability validation:** For each high-value service, attempt a benign request (e.g., `GET /` on Elasticsearch :9200, `PING` on Redis :6379).
- **Sample output (redacted):**
  ```
  Host: 203.0.113.5
  Port: 9200 (open)
  Service: Elasticsearch 7.17.9
  Banner: {"name":"target-prod","cluster_name":"elasticsearch","cluster_uuid":"***"}
  Verification: curl http://203.0.113.5:9200/_cat/indices?v → returns 12 indices
  ```

## 6. Impact Assessment

- **CWE:** CWE-200 (Information Exposure), CWE-306 (Missing Authentication for Critical Function)
- **CVSS v3.1:** 4.0–9.1 (Medium–Critical) depending on exposed service — unauthenticated Elasticsearch :9200 is 7.5, open Redis :6379 with persistence is 8.1
- **Real-world consequences:** Data exposure via unauthenticated databases, remote code execution through vulnerable service versions, pivoting to internal networks via exposed management interfaces

## 7. Mitigation & Defense Recommendations

- **Short-term:** Restrict access to management ports (9200, 6379, 27017, etc.) via firewall rules; bind services to localhost only.
- **Long-term:** Implement network segmentation; deploy a WAF with port-scan detection; disable unnecessary services; use VPN/bastion hosts for administrative access.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.5 | 5-MINUTE RULE — don't waste time on dead/non-responsive hosts; scan for 5 minutes, log result, move on |
| Rule-6.18 | MOBILE — mobile API endpoints often run on non-standard ports; check 8080, 8443, 3000, 5000 in addition to standard |

## 9. References

[^1]: projectdiscovery/naabu docs — https://github.com/projectdiscovery/naabu (accessed 2026-07-06)
[^2]: nmap docs — https://nmap.org/docs.html (accessed 2026-07-06)
[^3]: RustScan GitHub — https://github.com/RustScan/RustScan (accessed 2026-07-06)
[^4]: httpx — https://github.com/projectdiscovery/httpx (accessed 2026-07-06)
