# SMB Null Session Enumeration

**Category:** Network Security Assessment
**Sub-Category (if any):** Windows Post-Exploitation / Reconnaissance
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Written authorization for network-level testing; confirmation that target domain hosts are owned/operated by the program.
- Legal note: [Reference to internal rule]^[Rule-2.1]

## 2. Overview
SMB null sessions exploit legacy Windows authentication mechanisms that allow an unauthenticated attacker to establish a session with an SMB server without valid credentials, typically over TCP/445 or TCP/139. By connecting as the anonymous/logon user, attackers can enumerate domain users, groups, shares, password policies, and system information. While mitigated in modern Windows environments (post-Windows 2003), legacy configurations, domain controller misconfigurations, or improperly hardened NAS/Samba appliances may still expose this vector. Enumeration via tools like `rpcclient`, `enum4linux`, `smbclient`, and Impacket's `samrdump` and `lookupsid` yields valuable intelligence for lateral movement or credential attacks.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| impacket | v0.11.0 | `pipx install impacket` | [Link][^impacket-source] |
| enum4linux | v0.9.1 | `apt install enum4linux` or `git clone` | [Link][^enum4linux-source] |
| rpcclient | Part of samba-common-bin v4.x | `apt install samba-common-bin` | [Repo][^samba-repo] |
| smbclient | Part of smbclient v4.x | `apt install smbclient` | [Repo][^samba-repo] |
| nmap | v7.94 | `apt install nmap` | [Link][^nmap-source] |

## 4. Step-by-Step Procedure

### 4.1 Port Scan for SMB Services
```bash
nmap -p 139,445 --open -sV -sC -T4 -oA smb_scan <target>
```

> **Tip:** Use `-sU --top-ports 20` to check UDP/137 and UDP/138 (NetBIOS).

### 4.2 Null Session Test with smbclient
```bash
smbclient -L //<target>/ -N
```
If successful, you will see share listing without credentials. An `NT_STATUS_ACCESS_DENIED` response indicates null sessions are blocked.

### 4.3 Null Session Enumeration with rpcclient
```bash
rpcclient -U "" -N <target>
```
Once in the interactive shell:
```
srvinfo
enumdomusers
enumdomgroups
lookupnames administrator
enumalsgroups builtin
querydominfo
```

### 4.4 Automated Enumeration with enum4linux
```bash
enum4linux -a <target>
```
Flags:
- `-U` — enumerate users
- `-S` — enumerate shares
- `-P` — password policy
- `-G` — enumerate groups
- `-a` — all of the above

### 4.5 Impacket — samrdump
```bash
impacket-samrdump <target> -no-pass
```

### 4.6 Impacket — lookupsid
```bash
impacket-lookupsid <target> -no-pass
```
This brute-forces SID ranges to enumerate local and domain users and groups.

### 4.7 Anonymous SMB Logon Test
```bash
smbclient //<target>/IPC$ -N
```
Connect to IPC$ share with no password. If successful, attempt named pipe enumeration:
```bash
rpcclient -U "" -N -c "lsaenumsid" <target>
```

> **Tip:** Some appliances allow null sessions to IPC$ but restrict RPC calls. Always test multiple techniques.

## 5. Verification & Validation
- **Null session confirmed:** `smbclient -L //<target>/ -N` returns share list without prompting for credentials.
- **User enumeration validated:** `enum4linux -U <target>` returns a list of valid usernames.
- **False positive check:** Run the same commands against a known-hardened target to verify tool output differs.

Sample expected output for a vulnerable target:
```
$ smbclient -L //192.168.1.100/ -N
Sharename       Type      Comment
---------       ----      -------
ADMIN$          Disk      Remote Admin
C$              Disk      Default share
IPC$            IPC       Remote IPC
Users           Disk      
```

## 6. Impact Assessment
- **CWE-287:** Improper Authentication (CWE-287)
- **CWE-200:** Information Exposure (CWE-200)
- **CVSS v3.1:** 7.5 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N) — High severity when user/sid enumeration succeeds
- **Real-world consequences:** Account mapping for password spraying; identifying privileged accounts; discovering writable shares for malware deployment; domain trust enumeration for lateral movement.

## 7. Mitigation & Defense Recommendations
- **Short-term:** Restrict anonymous access via Group Policy: `Network access: Do not allow anonymous enumeration of SAM accounts`; disable `RestrictAnonymous` registry key.
- **Long-term:** Upgrade legacy systems; disable SMBv1; enforce SMB signing; use firewall rules to restrict SMB to trusted subnets; migrate to Kerberos-only authentication where possible.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-2.1 | READ FULL SCOPE — Verify target is in scope before testing. |
| Rule-3.1 | Engagement context — Authorized testing only; no testing outside explicit program authorization. |

## 9. References
[^1]: Impacket — "Impacket: Collection of Python classes for working with network protocols." GitHub. https://github.com/fortra/impacket. Accessed 2026-07-06.
[^2]: enum4linux — "enum4linux: A tool for enumerating information from Windows and Samba systems." https://github.com/CiscoCXSecurity/enum4linux. Accessed 2026-07-06.
[^3]: Microsoft — "Network access: Do not allow anonymous enumeration of SAM accounts and shares." Microsoft Security Docs. https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-do-not-allow-anonymous-enumeration-of-sam-accounts-and-shares. Accessed 2026-07-06.
[^4]: Microsoft — "RestrictAnonymous registry setting." https://learn.microsoft.com/en-us/windows/win32/secmgmt/restrictanonymous. Accessed 2026-07-06.
[^impacket-source]: https://github.com/fortra/impacket
[^enum4linux-source]: https://github.com/CiscoCXSecurity/enum4linux
[^samba-repo]: https://github.com/samba-team/samba
[^nmap-source]: https://nmap.org/
[^Rule-2.1]: Rule-2.1: Always read the full scope definition; test only explicitly authorized targets.
[^Rule-3.1]: Rule-3.1: All testing must occur within authorized engagement context with appropriate permissions.
