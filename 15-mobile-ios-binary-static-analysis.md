# iOS Application Security Testing — Binary Static Analysis

**Category:** Mobile Security
**Sub-Category (if any):** iOS
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Permission to decompile and analyze the in-scope iOS application. Requires a macOS or Linux host with the IPA file obtained from a legitimate source (App Store download, MDM distribution, or authorized tester provisioning). A jailbroken iOS device is recommended for runtime analysis but not required for static analysis.
- Legal note: Only test applications that are explicitly in-scope. Do not distribute decompiled source code or re-signed IPAs. Do not test on production user devices without authorization. Testing must comply with Apple's ToS and the program's rules.[^Rule-6.18]

## 2. Overview
iOS application binary analysis uncovers vulnerabilities at the compiled code level. Mach-O header inspection reveals stack canary status, PIE (Position Independent Executable) support, and encryption status. Strings extraction can leak API keys, endpoints, and authentication tokens. class-dump exposes Objective-C class interfaces, method signatures, and properties, revealing hidden functionality. Reverse engineering with Hopper or Ghidra enables analysis of `NSURLSession` networking logic, insecure certificate handling, and hardcoded credentials. Plist files often store sensitive data in plaintext. This guide covers systematic IPA extraction, binary analysis, code disassembly, and identification of common iOS vulnerabilities. Mobile static analysis is the first step before any dynamic testing and must be performed comprehensively.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| unzip / ditto | System | Pre-installed on macOS | — |
| strings (binutils) | System | Pre-installed on macOS/Linux | — |
| otool / xcrun | System | Part of Xcode CLI tools: `xcode-select --install` | [Link][^xcrun] |
| class-dump | Latest | `brew install class-dump` or download from website | [Link][^classdump] |
| Hopper Disassembler | v5.x | Download from website (trial available) | [Link][^hopper] |
| Ghidra | v11.x | `brew install ghidra` or download from website | [Link][^ghidra] |
| jq | v1.6 | `apt install jq` / `brew install jq` | [Link][^jq] |
| PlistBuddy | System | Pre-installed on macOS (`/usr/libexec/PlistBuddy`) | — |

## 4. Step-by-Step Procedure

### 4.1 IPA Extraction and Structure Analysis

Extract the IPA file:
```bash
unzip target.ipa -d ./target_ipa
```

Inspect the application bundle structure:
```bash
ls -la target_ipa/Payload/
ls -la target_ipa/Payload/TargetApp.app/
```

Typical IPA structure:
```
Payload/
└── TargetApp.app/
    ├── TargetApp            (main executable — Mach-O binary)
    ├── Info.plist           (metadata, permissions)
    ├── embedded.mobileprovision (provisioning profile)
    ├── *.lproj/             (localization files)
    ├── *.nib / *.storyboardc (UI files)
    ├── *.plist              (configuration files)
    └── Frameworks/          (embedded frameworks)
```

### 4.2 Mach-O Header and Binary Properties

Inspect the Mach-O binary:
```bash
file target_ipa/Payload/TargetApp.app/TargetApp
# Expected: "Mach-O 64-bit executable arm64"

# Check encryption status (P encrypted = App Store fairplay encrypted)
otool -l target_ipa/Payload/TargetApp.app/TargetApp | grep -A4 "LC_ENCRYPTION_INFO"
# Output: cryptid 0 = unencrypted (decrypted dump), cryptid 1 = encrypted
```

Check for stack canaries:
```bash
otool -I -v target_ipa/Payload/TargetApp.app/TargetApp | grep "___stack_chk_fail"
# If present, stack canaries are enabled. If absent, the binary is compiled without stack protection.
```

Check for PIE support:
```bash
otool -h -v target_ipa/Payload/TargetApp.app/TargetApp | grep "PIE"
# Absence means the binary is not Position Independent (ASLR not fully applied).
```

Check for ARC (Automatic Reference Counting):
```bash
otool -I -v target_ipa/Payload/TargetApp.app/TargetApp | grep "_objc_release"
# Presence indicates ARC is enabled (good for memory safety).
```

### 4.3 Strings Extraction and Analysis

Extract all strings from the binary:
```bash
strings target_ipa/Payload/TargetApp.app/TargetApp > ./target_strings.txt
```

Search for sensitive strings:
```bash
# API endpoints
grep -E 'https?://[a-zA-Z0-9./_-]+' target_strings.txt | sort -u

# API keys and secrets
grep -iE 'api[_-]?key|apikey|secret|token|password|bearer|authorization' target_strings.txt

# JWT tokens
grep -E 'eyJ[a-zA-Z0-9_-]+\.eyJ[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+' target_strings.txt

# AWS/GCP/Azure URLs
grep -iE 's3\.amazonaws\.com|storage\.googleapis\.com|blob\.core\.windows\.net' target_strings.txt

# Internal hostnames
grep -iE 'internal|staging|dev|test|localhost|10\.|192\.168\.|172\.' target_strings.txt
```

### 4.4 class-dump for Objective-C Interface Analysis

Dump all Objective-C class interfaces:
```bash
class-dump target_ipa/Payload/TargetApp.app/TargetApp > ./target_classes.txt
```

Analyze the class dump for sensitive methods:
```bash
# Search for authentication methods
grep -iE 'login|authenticate|token|session|keychain' target_classes.txt

# Search for networking methods
grep -iE 'NSURLSession|NSURLConnection|request|response|dataTask' target_classes.txt

# Search for insecure data handling
grep -iE 'NSUserDefaults|writeToFile|initWithData|base64' target_classes.txt

# Search for webview-related classes
grep -iE 'WKWebView|UIWebView|JavaScript|evaluateJavaScript' target_classes.txt
```

Example class-dump output indicating a potential vulnerability:
```
@interface LoginManager : NSObject
- (NSString *)getAuthToken;
- (void)setAuthToken:(NSString *)token;
- (BOOL)isAuthenticated;
- (void)loginWithUsername:(NSString *)username password:(NSString *)password;
// @property NSString *baseURL;  // Internal API endpoint
@end
```

### 4.5 Info.plist Analysis

Inspect the Info.plist for security-relevant keys:
```bash
# App Transport Security (ATS)
/usr/libexec/PlistBuddy -c "Print NSAppTransportSecurity" target_ipa/Payload/TargetApp.app/Info.plist 2>/dev/null

# Check for NSAllowsArbitraryLoads (disables ATS)
/usr/libexec/PlistBuddy -c "Print NSAppTransportSecurity:NSAllowsArbitraryLoads" target_ipa/Payload/TargetApp.app/Info.plist 2>/dev/null

# Check for insecure exception domains
/usr/libexec/PlistBuddy -c "Print NSAppTransportSecurity:NSExceptionDomains" target_ipa/Payload/TargetApp.app/Info.plist 2>/dev/null
```

If `NSAllowsArbitraryLoads` is `true`, the app allows plaintext HTTP — an easy finding.

Check for URL schemes and exported activities:
```bash
/usr/libexec/PlistBuddy -c "Print CFBundleURLTypes" target_ipa/Payload/TargetApp.app/Info.plist 2>/dev/null
/usr/libexec/PlistBuddy -c "Print CFBundleDocumentTypes" target_ipa/Payload/TargetApp.app/Info.plist 2>/dev/null
```

### 4.6 Plist File Analysis for Insecure Data Storage

Find all plist files in the bundle:
```bash
find target_ipa/Payload/TargetApp.app -name "*.plist" -exec echo "=== {} ===" \; -exec /usr/libexec/PlistBuddy -c Print {} \; 2>/dev/null
```

Check for hardcoded credentials or tokens in plist files:
```bash
find target_ipa/Payload/TargetApp.app -name "*.plist" -exec sh -c 'echo "=== $1 ===" && strings "$1" | grep -iE "password|token|secret|key|jwt"' _ {} \;
```

### 4.7 Reverse Engineering with Hopper/Ghidra

Open the binary in Hopper:
```bash
# Via GUI — drag TargetApp into Hopper
hopper target_ipa/Payload/TargetApp.app/TargetApp
```

Or in Ghidra (headless mode):
```bash
ghidraHeadless /tmp/ghidra_projects -import target_ipa/Payload/TargetApp.app/TargetApp -analysisTimeout 300
```

Key areas to analyze:

**NSURLSession networking logic:**
- Search for `dataTaskWithRequest:` or `dataTaskWithURL:` — inspect the request URL construction.
- Check if certificate validation is implemented in `URLSession:didReceiveChallenge:completionHandler:`.
- Look for `disposition = NSURLSessionAuthChallengeUseCredential` bypassing certificate checks.

**Insecure certificate handling:**
In decompiled code, search for:
```
[challenge.protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust]
```
If the code calls `SecTrustEvaluate` and always returns `useCredential`, the app accepts self-signed certificates.

**Keychain data identification:**
Search for `SecItemAdd`, `SecItemCopyMatching`, `kSecClass`, `kSecAttrService`, `kSecAttrAccount` in the disassembly.

### 4.8 Provisioning Profile Analysis

Inspect the embedded provisioning profile:
```bash
# Decode the plist from the mobileprovision file (CMS signed)
security cms -D -i target_ipa/Payload/TargetApp.app/embedded.mobileprovision > ./profile.plist
/usr/libexec/PlistBuddy -c "Print" profile.plist
```

Check for:
- Expired profiles (app should not be in production with an expired profile)
- Excessive device IDs in the provisioning profile
- Development vs. Distribution profile (a development profile in production is a finding)

## 5. Verification & Validation

Confirm findings:

```bash
# Verify ATS bypass
/usr/libexec/PlistBuddy -c "Print NSAppTransportSecurity" Info.plist
# If NSAllowsArbitraryLoads is true, all HTTP traffic is unencrypted

# Verify stack canaries absence
otool -I -v TargetApp | grep stack_chk
# Empty output = no stack protection

# Verify PIE
otool -h -v TargetApp | grep PIE
# No output = ASLR partially disabled

# Verify exposed API keys in strings
grep -oE 'https?://internal\.target\.com/[a-zA-Z0-9/]+' target_strings.txt | head -5

# Verify hardcoded tokens
grep -oE 'eyJ[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+' target_strings.txt
```

**Valid findings must include:**
- The specific command output showing the vulnerability.
- For hardcoded secrets: the actual secret (redacted if sharing publicly) and where it was found.
- For binary-level issues (no PIE, no stack canaries): the `otool` output and explanation of impact.
- Screenshot of the Hopper/Ghidra decompiler view for code-level findings.

## 6. Impact Assessment

**CWE:** CWE-312 (Cleartext Storage of Sensitive Information), CWE-319 (Cleartext Transmission of Sensitive Information), CWE-798 (Use of Hard-coded Credentials), CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor), CWE-120 (Buffer Copy without Checking Size of Input — relevant to missing stack canaries).

**CVSS v3.1 estimates:**
- `NSAllowsArbitraryLoads` = `true` (no ATS): **7.5 (High)** — AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N
- Hardcoded API key in binary strings: **8.2 (High)** — AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N
- No stack canary (binary security): **6.5 (Medium)** — AV:P/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H
- No PIE support (ASLR partially disabled): **5.3 (Medium)** — AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L/A:L
- Hardcoded JWT token in class-dump method: **9.1 (Critical)** — AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H

**Real-world consequences:** Multiple high-profile iOS apps (including Uber, LinkedIn, and banking apps) have been found with hardcoded AWS keys, JWT tokens, and internal API endpoints exposed via simple `strings` analysis. The absence of PIE and stack canaries indicates poor security posture and increases exploitability against memory corruption vulnerabilities.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Remove all hardcoded secrets from the binary; use runtime fetch from a secure backend.
- Always enable `NSAppTransportSecurity` with `NSAllowsArbitraryLoads = false` in production.
- Enable PIE and stack canaries in Xcode build settings (they are default in modern Xcode but can be disabled).
- Strip debug symbols before App Store submission (`STRIP_INSTALLED_PRODUCT = YES`).

**Long-term:**
- Use server-side key delivery with device attestation (Apple App Attest) instead of embedded secrets.
- Implement certificate pinning at the `URLSession:didReceiveChallenge:` delegate level.
- Run binary analysis in CI/CD using open-source tools (MobSF, objection) to catch regressions.
- Regularly scan releases with commercial tools (Verimatrix, NowSecure) for static issues.
- Obfuscate sensitive strings using compile-time encryption (e.g., using `@""` splitting or XOR at init).

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.18 | Mobile applications have a fundamentally different attack surface. iOS findings from binary static analysis (hardcoded secrets, ATS bypass, binary security flags, class-dump exposure) are scored based on their unique mobile impact. |
| Rule-7.17 | Credential exposure findings require proof that the exposed secret grants access (e.g., use the API key to call the authenticated endpoint). |
| Rule-5.04 | iOS findings must specify the minimum iOS version where the vulnerability is exploitable, as ATS behavior differs across versions. |

## 9. References

[^1]: OWASP Mobile Security Testing Guide — "iOS Testing Guide". https://owasp.org/www-project-mobile-security-testing-guide/. Accessed 2026-07-06.
[^2]: Apple Developer Documentation — "Information Property List". https://developer.apple.com/documentation/bundleresources/information_property_list. Accessed 2026-07-06.
[^3]: class-dump — "Generate Objective-C headers from Mach-O files". https://github.com/nygard/class-dump. Accessed 2026-07-06.
[^4]: Ghidra — "Software Reverse Engineering Framework". https://ghidra-sre.org/. Accessed 2026-07-06.
[^5]: Hopper Disassembler. https://www.hopperapp.com/. Accessed 2026-07-06.
[^6]: Apple — "App Transport Security (ATS)". https://developer.apple.com/documentation/security/preventing_insecure_network_connections. Accessed 2026-07-06.
[^7]: OWASP iOS Top 10. https://owasp.org/www-project-mobile-top-10/. Accessed 2026-07-06.
[^8]: NCC Group — "iOS Application Security Testing Guide". https://www.nccgroup.com/us/our-research/ios-application-security-testing/. Accessed 2026-07-06.
[^xcrun]: Apple Xcode CLI Tools. https://developer.apple.com/xcode/. Accessed 2026-07-06.
[^classdump]: class-dump GitHub Repository. https://github.com/nygard/class-dump. Accessed 2026-07-06.
[^hopper]: Hopper Disassembler Official Site. https://www.hopperapp.com/. Accessed 2026-07-06.
[^ghidra]: Ghidra Official Site. https://ghidra-sre.org/. Accessed 2026-07-06.
[^jq]: jq Official Site. https://jqlang.org/. Accessed 2026-07-06.
[^Rule-6.18]: Internal Rule 6.18: "MOBILE = DIFFERENT ATTACK SURFACE. iOS findings are evaluated in the context of mobile threat models, not web application standards. Binary static analysis findings (hardcoded secrets, ATS bypass, class-dump exposure, PIE/stack canary absence) are scored based on iOS-specific impact."
