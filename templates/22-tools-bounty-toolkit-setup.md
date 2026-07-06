# Bug Bounty Toolkit Setup Guide

**Category:** Tools
**Sub-Category (if any):** Environment Setup
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: You must own or have authorization to test all target domains.
- Legal note: Only use these tools against authorized targets. Unauthorized scanning may be illegal. [Reference to internal rule]^[Rule-1]

## 2. Overview

A properly configured bug bounty toolkit is the foundation of efficient recon and exploitation. This guide covers installing essential Go-based tools (subfinder, httpx, dnsx, nuclei, katana, ffuf, anew, gf, interactsh-client), Python tools (arjun, sqlmap, dalfox, xsstrike), and downloading curated wordlists (SecLists, PayloadsAllTheThings). All tools are open-source and maintained by the security community. The setup script below can be run on a fresh Ubuntu/Debian or Kali Linux installation. Total install time is approximately 15–30 minutes depending on internet speed.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Go | v1.22+ | See go.dev/dl | [Link][^go-install] |
| subfinder | v2.6.6+ | `go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` | [Link][^pd-github] |
| httpx | v1.6.0+ | `go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest` | [Link][^pd-github] |
| dnsx | v1.2.0+ | `go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest` | [Link][^pd-github] |
| nuclei | v3.3.0+ | `go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` | [Link][^pd-github] |
| katana | v1.1.0+ | `go install -v github.com/projectdiscovery/katana/cmd/katana@latest` | [Link][^pd-github] |
| ffuf | v2.1.0+ | `go install -v github.com/ffuf/ffuf/v2@latest` | [Link][^ffuf-github] |
| anew | v0.1.1+ | `go install -v github.com/tomnomnom/anew@latest` | [Link][^anew-github] |
| gf | v0.0.0+ | `go install -v github.com/tomnomnom/gf@latest` | [Link][^gf-github] |
| interactsh-client | v1.2.0+ | `go install -v github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest` | [Link][^pd-github] |
| arjun | v2.2.0+ | `pipx install arjun` (or `pip3 install arjun`) | [Link][^arjun-github] |
| sqlmap | v1.8+ | `pipx install sqlmap` (or `pip3 install sqlmap`) | [Link][^sqlmap-github] |
| dalfox | v2.9.0+ | `go install -v github.com/hahwul/dalfox/v2@latest` | [Link][^dalfox-github] |
| xsstrike | v3.1+ | `git clone https://github.com/s0md3v/XSStrike && cd XSStrike && pip3 install -r requirements.txt` | [Link][^xsstrike-github] |

## 4. Step-by-Step Procedure

### 4.1 Full Automated Setup Script

Save the following as `setup-bb-toolkit.sh` and run it on a fresh Ubuntu/Debian or Kali system:

```bash
#!/bin/bash
set -euo pipefail

echo "[*] Starting Bug Bounty Toolkit Setup..."
echo "[*] Date: $(date)"

# Update system
sudo apt update -y && sudo apt upgrade -y

# Install system dependencies
sudo apt install -y git curl wget unzip build-essential python3 python3-pip \
    python3-venv jq nmap masscan chromium-browser libpcap-dev p7zip-full

# --- Install Go (if not present) ---
if ! command -v go &>/dev/null; then
    echo "[*] Installing Go..."
    wget -q https://go.dev/dl/go1.22.5.linux-amd64.tar.gz -O /tmp/go.tar.gz
    sudo rm -rf /usr/local/go
    sudo tar -C /usr/local -xzf /tmp/go.tar.gz
    echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bashrc
    export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
    rm /tmp/go.tar.gz
else
    echo "[+] Go already installed: $(go version)"
fi

mkdir -p $HOME/go/bin
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin

# Install pipx if not present
if ! command -v pipx &>/dev/null; then
    python3 -m pip install --user pipx
    python3 -m pipx ensurepath
    export PATH="$PATH:$HOME/.local/bin"
fi

# --- Install Go Tools ---
echo "[*] Installing ProjectDiscovery tools..."
declare -A GO_TOOLS=(
    ["subfinder"]="github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest"
    ["httpx"]="github.com/projectdiscovery/httpx/cmd/httpx@latest"
    ["dnsx"]="github.com/projectdiscovery/dnsx/cmd/dnsx@latest"
    ["nuclei"]="github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest"
    ["katana"]="github.com/projectdiscovery/katana/cmd/katana@latest"
    ["interactsh-client"]="github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest"
)

for tool in "${!GO_TOOLS[@]}"; do
    if ! command -v "$tool" &>/dev/null; then
        echo "  [+] Installing $tool..."
        go install -v "${GO_TOOLS[$tool]}"
    else
        echo "  [+] $tool already installed: $($tool -version 2>/dev/null || true)"
    fi
done

echo "[*] Installing complementary Go tools..."
GO_EXTRA=(
    "github.com/ffuf/ffuf/v2@latest"
    "github.com/tomnomnom/anew@latest"
    "github.com/tomnomnom/gf@latest"
    "github.com/hahwul/dalfox/v2@latest"
)

for pkg in "${GO_EXTRA[@]}"; do
    name=$(basename "$pkg" | cut -d@ -f1)
    if ! command -v "$name" &>/dev/null; then
        echo "  [+] Installing $name..."
        go install -v "$pkg"
    else
        echo "  [+] $name already installed"
    fi
done

# --- Install Python Tools ---
echo "[*] Installing Python tools via pipx..."
PYTHON_TOOLS=("arjun" "sqlmap")
for tool in "${PYTHON_TOOLS[@]}"; do
    if ! command -v "$tool" &>/dev/null; then
        echo "  [+] Installing $tool..."
        pipx install "$tool"
    else
        echo "  [+] $tool already installed"
    fi
done

# XSStrike (clone-based)
if [ ! -d "$HOME/tools/XSStrike" ]; then
    echo "  [+] Installing XSStrike..."
    mkdir -p "$HOME/tools"
    git clone https://github.com/s0md3v/XSStrike "$HOME/tools/XSStrike"
    cd "$HOME/tools/XSStrike"
    pip3 install -r requirements.txt
    # Create symlink
    sudo ln -sf "$HOME/tools/XSStrike/xsstrike.py" /usr/local/bin/xsstrike
else
    echo "  [+] XSStrike already cloned"
fi

# --- Download Wordlists ---
echo "[*] Downloading wordlists..."
mkdir -p "$HOME/wordlists"

# SecLists
if [ ! -d "$HOME/wordlists/SecLists" ]; then
    echo "  [+] Downloading SecLists (this may take a while)..."
    git clone --depth 1 https://github.com/danielmiessler/SecLists.git "$HOME/wordlists/SecLists"
else
    echo "  [+] SecLists already present"
fi

# PayloadsAllTheThings
if [ ! -d "$HOME/wordlists/PayloadsAllTheThings" ]; then
    echo "  [+] Downloading PayloadsAllTheThings..."
    git clone --depth 1 https://github.com/swisskyrepo/PayloadsAllTheThings.git "$HOME/wordlists/PayloadsAllTheThings"
else
    echo "  [+] PayloadsAllTheThings already present"
fi

# Nuclei templates
echo "[*] Updating Nuclei templates..."
nuclei -update-templates 2>/dev/null || true

# --- Verification ---
echo ""
echo "[*] === VERIFICATION ==="
echo "Go:       $(go version 2>/dev/null || echo 'NOT FOUND')"
echo "--- Go Tools ---"
for t in subfinder httpx dnsx nuclei katana ffuf anew gf interactsh-client dalfox; do
    ver=$(command -v "$t" && $t -version 2>/dev/null | head -1 || echo "NOT FOUND")
    echo "  $t: $ver"
done
echo "--- Python Tools ---"
for t in arjun sqlmap; do
    ver=$(command -v "$t" && $t --version 2>/dev/null | head -1 || echo "NOT FOUND")
    echo "  $t: $ver"
done
echo "--- XSStrike ---"
echo "  xsstrike: $(command -v xsstrike || echo 'check $HOME/tools/XSStrike/')"
echo "--- Wordlists ---"
for w in "$HOME/wordlists/SecLists" "$HOME/wordlists/PayloadsAllTheThings"; do
    if [ -d "$w" ]; then
        size=$(du -sh "$w" 2>/dev/null | cut -f1)
        echo "  $w: $size"
    fi
done
echo "[*] Setup complete!"
```

Make the script executable and run it:

```bash
chmod +x setup-bb-toolkit.sh
./setup-bb-toolkit.sh
```

### 4.2 Manual Verification Commands

After setup, verify each tool individually:

```bash
# Subdomain enumeration
subfinder -d example.com -silent | head -5

# HTTP probing
httpx -l subdomains.txt -title -status-code -tech-detect | head -10

# DNS resolution
dnsx -l subdomains.txt -a -resp | head -5

# Vulnerability scanning
nuclei -l live_hosts.txt -t cves/ -severity critical,high -rate-limit 50

# Web crawling
katana -u https://target.com -depth 2 -jc -kf all | head -20

# Directory fuzzing
ffuf -u https://target.com/FUZZ -w ~/wordlists/SecLists/Discovery/Web-Content/common.txt -mc 200,301,302,403 -ac

# Parameter discovery
arjun -u https://target.com/api/endpoint --get

# XSS scanning
dalfox url https://target.com/page?q=test

# Out-of-band interaction
interactsh-client -v
```

> **Tip:** Store API keys for subfinder (Censys, Shodan, SecurityTrails, etc.) in `~/.config/subfinder/provider-config.yaml` to maximize results.

## 5. Verification & Validation

**Checklist to confirm correct installation:**

1. Run `setup-bb-toolkit.sh` — it must exit with exit code 0 and all tools listed as "already installed" or showing a version string.
2. Run each verification command from Section 4.2 — all must produce output (no "command not found").
3. Wordlists are present: `ls ~/wordlists/SecLists` shows subdirectories; `du -sh ~/wordlists/SecLists` shows >500 MB.
4. Nuclei templates are present: `ls ~/nuclei-templates/` shows CVE, exposures, misconfiguration directories.

**Sample verification output:**

```
Go:       go version go1.22.5 linux/amd64
subfinder: Current Version: v2.6.6
httpx: Current Version: v1.6.0
dnsx: Current Version: v1.2.0
nuclei: Current Version: v3.3.0
katana: Current Version: v1.1.0
ffuf: v2.1.0
anew: anew v0.1.1
gf: gf: (version unknown)
interactsh-client: Current Version: v1.2.0
dalfox: v2.9.0
arjun: arjun v2.2.0
sqlmap: 1.8
xsstrike: /usr/local/bin/xsstrike
SecLists: ~/wordlists/SecLists: 620M
PayloadsAllTheThings: ~/wordlists/PayloadsAllTheThings: 180M
```

## 6. Impact Assessment

- **CWE:** N/A (tooling setup, not a vulnerability)
- **CVSS Estimate:** N/A
- **Real-world consequences:** A misconfigured or incomplete toolkit leads to missed subdomains, undetected vulnerabilities, and wasted time. Tools installed from untrusted sources (PPAs, random scripts) can introduce supply-chain risk. Always pin versions and verify checksums where possible.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Run the setup script on a dedicated VM or VPS, not your main workstation.
- Store API keys in `~/.config/` and restrict permissions (`chmod 600`).
- Use `pipx` (not `pip3 --user`) to sandbox Python tools.

**Long-term:**
- Maintain a version-pinned requirements file or Docker image for reproducible builds.
- Regularly update tools: `go install ...@latest` and `pipx upgrade-all`.
- Periodically audit installed tools for known vulnerabilities (e.g., `nuclei -update-templates` updates the template database).

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-1 | General setup: environment must be properly configured before testing begins. |

## 9. References

[^1]: ProjectDiscovery GitHub Organization, https://github.com/projectdiscovery, accessed 2026-07-06.
[^2]: ffuf — Fuzz Faster U Fool, https://github.com/ffuf/ffuf, accessed 2026-07-06.
[^3]: Tomnomnom Tools (anew, gf), https://github.com/tomnomnom, accessed 2026-07-06.
[^4]: Dalfox — XSS Scanner, https://github.com/hahwul/dalfox, accessed 2026-07-06.
[^5]: Arjun — HTTP Parameter Discovery, https://github.com/s0md3v/Arjun, accessed 2026-07-06.
[^6]: sqlmap — Automatic SQL Injection Tool, https://github.com/sqlmapproject/sqlmap, accessed 2026-07-06.
[^7]: XSStrike — XSS Detection Suite, https://github.com/s0md3v/XSStrike, accessed 2026-07-06.
[^8]: SecLists, https://github.com/danielmiessler/SecLists, accessed 2026-07-06.
[^9]: PayloadsAllTheThings, https://github.com/swisskyrepo/PayloadsAllTheThings, accessed 2026-07-06.
[^10]: Go Installation Documentation, https://go.dev/doc/install, accessed 2026-07-06.
[^pd-github]: https://github.com/projectdiscovery
[^ffuf-github]: https://github.com/ffuf/ffuf
[^anew-github]: https://github.com/tomnomnom/anew
[^gf-github]: https://github.com/tomnomnom/gf
[^dalfox-github]: https://github.com/hahwul/dalfox
[^arjun-github]: https://github.com/s0md3v/Arjun
[^sqlmap-github]: https://github.com/sqlmapproject/sqlmap
[^xsstrike-github]: https://github.com/s0md3v/XSStrike
[^go-install]: https://go.dev/doc/install
[^Rule-1]: Internal rule: General environment setup must be completed before testing.
