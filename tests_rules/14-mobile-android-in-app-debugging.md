# Android Application Security Testing — In-App Debugging & Static/Dynamic Analysis

**Category:** Mobile Security
**Sub-Category (if any):** Android
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Permission to decompile, analyze, and dynamically test the in-scope Android application. Requires a physical Android device (with developer options enabled) or an Android emulator (API 28+). Root access on the test device is recommended but not strictly required when using objection/Frida in non-root mode.
- Legal note: Only test applications that are explicitly in-scope. Do not distribute decompiled source code. Do not test on production user devices. Testing must comply with the platform's ToS.[^Rule-6.18]

## 2. Overview
Android applications often expose sensitive functionality through insecure configurations: exported Activities (those with `android:exported="true"` and no permission guard), WebViews with `addJavascriptInterface` enabled, insecure data storage in SharedPreferences or SQLite databases, and debug flags left enabled in production builds. Dynamic analysis with Frida/objection allows bypassing SSL pinning, inspecting runtime method calls, and manipulating application behavior. This guide covers APK decompilation, AndroidManifest.xml analysis, static code review for common vulnerabilities, dynamic instrumentation, and network traffic interception. Mobile applications have a fundamentally different attack surface than web apps — debugging flags and insecure exports are consistently high-impact findings.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| apktool | v2.9.x | `brew install apktool` or download JAR from website | [Link][^apktool] |
| jadx-gui | v1.5.x | `brew install jadx` or `docker run -it --rm -v \`pwd\`:/data zegl/koodous-tools jadx` | [Link][^jadx] |
| Frida | v16.x | `pip install frida-tools` | [Link][^frida] |
| objection | v1.11.x | `pip install objection` | [Link][^objection] |
| Burp Suite Community | v2024.x | Download from official site | [Link][^burp] |
| Android SDK platform-tools | v34.x | `brew install android-platform-tools` | [Link][^adb] |
| dex2jar (optional) | v2.x | `brew install dex2jar` | [Link][^dex2jar] |

## 4. Step-by-Step Procedure

### 4.1 APK Acquisition and Decompilation

Pull the APK from a connected device or emulator:
```bash
adb shell pm list packages | grep TARGET_APP
adb shell pm path com.target.app
adb pull /data/app/com.target.app-XXXXX/base.apk ./target.apk
```

Decompile with apktool:
```bash
apktool d target.apk -o ./target_apktool
```

Decompile to Java with jadx:
```bash
jadx -d ./target_jadx target.apk
```

Launch the GUI for interactive analysis:
```bash
jadx-gui target.apk
```

### 4.2 AndroidManifest.xml Analysis

Extract and inspect the manifest:
```bash
cat target_apktool/AndroidManifest.xml
```

Check for exported components:
```bash
# Exported activities
grep -A2 'android:exported="true"' target_apktool/AndroidManifest.xml | grep -E 'activity|service|receiver'

# Debuggable flag
grep 'android:debuggable' target_apktool/AndroidManifest.xml

# Backup allowed
grep 'android:allowBackup' target_apktool/AndroidManifest.xml
```

Common high-risk manifest settings:
- `android:debuggable="true"` — Allows JDWP debugging.
- `android:allowBackup="true"` — Allows ADB backup to extract app data.
- Exported Activities with `intent-filter` and no `android:permission` — Can be invoked by any third-party app.

Launch an exported Activity via ADB:
```bash
adb shell am start -n com.target.app/.ui.SettingsActivity
adb shell am start -n com.target.app/.auth.LoginActivity --es "username" "test"
```

### 4.3 WebView Analysis

Search for WebView usage in decompiled code:
```bash
grep -r "WebView" target_jadx/ --include="*.java"
grep -r "addJavascriptInterface" target_jadx/ --include="*.java"
grep -r "setJavaScriptEnabled" target_jadx/ --include="*.java"
grep -r "loadUrl" target_jadx/ --include="*.java"
grep -r "shouldOverrideUrlLoading" target_jadx/ --include="*.java"
```

Check for insecure WebView configurations:
```java
// Vulnerable pattern — JavaScript interface exposed to all origins
webView.addJavascriptInterface(new Bridge(), "Android");
webView.getSettings().setJavaScriptEnabled(true);
webView.setWebChromeClient(new WebChromeClient());
webView.loadUrl("http://vulnerable-endpoint.com/data");
```

> **Tip:** `addJavascriptInterface` without proper origin validation allows arbitrary code execution via XSS in the WebView. The `@JavascriptInterface` annotation on exposed methods is a security control but does not prevent abuse from a compromised page.

### 4.4 Insecure Data Storage Analysis

Search for SharedPreferences usage:
```bash
grep -r "SharedPreferences" target_jadx/ --include="*.java"
grep -r "getSharedPreferences" target_jadx/ --include="*.java"
grep -r "putString\|putBoolean\|putInt" target_jadx/ --include="*.java"
```

Check for SQLite databases:
```bash
grep -r "SQLiteDatabase\|openOrCreateDatabase\|execSQL" target_jadx/ --include="*.java"
grep -r "rawQuery\|rawQueryWithFactory" target_jadx/ --include="*.java"
```

Search for hardcoded secrets:
```bash
grep -r -i "api_key\|apikey\|secret\|password\|token\|jwt\|bearer" target_jadx/ --include="*.java" --include="*.xml"
grep -r -E '"eyJ[a-zA-Z0-9_-]+\.eyJ[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+"' target_jadx/ --include="*.java"
```

Extract app data from a running device (if `allowBackup` is true):
```bash
adb backup -f target.ab -noapk com.target.app
dd if=target.ab bs=1 skip=24 | openssl zlib -d | tar xvf -
```

### 4.5 Network Traffic Analysis with Burp Suite

Configure the device proxy:
```bash
# Set device proxy to Burp (requires Wi-Fi settings)
adb shell settings put global http_proxy 192.168.1.X:8080

# Install Burp CA certificate
adb push ~/Downloads/cacert.der /sdcard/
adb shell && su
mount -o remount,rw /system
cp /sdcard/cacert.der /system/etc/security/cacerts/9a5ba575.0
chmod 644 /system/etc/security/cacerts/9a5ba575.0
reboot
```

Intercept traffic in Burp Suite:
- Proxy > Intercept > "Intercept is on"
- Browse the target application and observe HTTP/HTTPS requests.

### 4.6 SSL Pinning Bypass with Frida/objection

Install Frida server on the device:
```bash
adb push frida-server-16.x.x-android-arm64 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell /data/local/tmp/frida-server &
```

Use objection for automated bypass:
```bash
objection -g com.target.app explore

# Inside objection console:
android sslpinning disable
android root disable
```

Or use Frida directly:
```bash
# Universal SSL pinning bypass script
frida -U -f com.target.app -l frida-script.js --no-pause
```

Example Frida script (`frida-script.js`):
```javascript
Java.perform(function() {
    var SSLContext = Java.use('javax.net.ssl.SSLContext');
    SSLContext.init.overload('[Ljavax.net.ssl.KeyManager;', '[Ljavax.net.ssl.TrustManager;', 'java.security.SecureRandom').implementation = function(a, b, c) {
        console.log('SSLContext.init hooked');
        var TrustManager = Java.registerClass({
            name: 'com.example.CustomTrustManager',
            implements: [Java.use('javax.net.ssl.X509TrustManager')],
            methods: {
                checkClientTrusted: function() {},
                checkServerTrusted: function() {},
                getAcceptedIssuers: function() { return []; }
            }
        });
        b = [TrustManager.$new()];
        this.init(a, b, c);
    };
});
```

### 4.7 Runtime Method Hooking and Analysis

Hook specific methods with Frida:
```bash
# Trace all method calls in a class
frida -U -f com.target.app --no-pause -l hook.js
```

`hook.js`:
```javascript
Java.perform(function() {
    var TargetClass = Java.use('com.target.app.api.ApiClient');
    TargetClass.getAuthToken.implementation = function() {
        console.log('getAuthToken called');
        var ret = this.getAuthToken();
        console.log('Token: ' + ret);
        return ret;
    };

    var HttpURLConnection = Java.use('java.net.HttpURLConnection');
    HttpURLConnection.setRequestProperty.overload('java.lang.String', 'java.lang.String').implementation = function(key, value) {
        console.log('Request Header: ' + key + ' = ' + value);
        return this.setRequestProperty(key, value);
    };
});
```

## 5. Verification & Validation

Confirm findings:

```bash
# Verify debuggable app
adb shell dumpsys package com.target.app | grep flags

# Verify exported Activity launch
adb shell am start -n com.target.app/.secret.AdminActivity
# If it opens without authentication, this is a valid finding

# Verify data extraction
adb backup -f extracted.ab com.target.app && strings extracted.ab | grep -i "password\|token\|secret"

# Verify SSL bypass is working (observe encrypted traffic now readable in Burp)
frida -U -f com.target.app -l ssl-bypass.js
# Check Burp Proxy > HTTP History for decrypted traffic
```

**Valid findings must include:**
- The exact code snippet from decompiled sources showing the vulnerability.
- A PoC demonstrating the exploit (e.g., exported Activity launched, data extracted, or traffic intercepted).
- Screenshots of Burp traffic showing decrypted requests and responses.

## 6. Impact Assessment

**CWE:** CWE-276 (Incorrect Default Permissions), CWE-749 (Exposed Dangerous Method or Function), CWE-312 (Cleartext Storage of Sensitive Information), CWE-319 (Cleartext Transmission of Sensitive Information).

**CVSS v3.1 estimates:**
- Exported Activity exposing admin functionality: **8.2 (High)** — AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N
- WebView `addJavascriptInterface` with XSS: **8.8 (High)** — AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H
- `android:debuggable="true"` on production build: **6.5 (Medium)** — AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N
- Cleartext token/password in SharedPreferences: **7.5 (High)** — AV:P/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N

**Real-world consequences:** Uber (2017) exposed an API token in a GitHub repo via a hardcoded Android app key. TikTok had multiple exported Activity vulnerabilities leading to account takeover. Banking apps frequently expose debug endpoints leading to balance manipulation.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Set `android:debuggable="false"` and `android:allowBackup="false"` in production builds.
- Add permission checks to all exported Activities (`android:permission`).
- Remove `addJavascriptInterface` where not required; validate origins for necessary uses.
- Enable ProGuard/R8 obfuscation and remove all debug logging.

**Long-term:**
- Implement runtime application self-protection (RASP) with integrity checks.
- Use certificate pinning with a robust fallback strategy.
- Store secrets using Android Keystore or EncryptedSharedPreferences.
- Run a security linter (MobSF or QARK) in CI/CD pipelines.
- Perform regular penetration testing on release builds, not debug builds.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-6.18 | Mobile applications have a fundamentally different attack surface. Findings from mobile testing (e.g., debuggable apps, exported components, insecure WebViews, local data storage) are scored based on their unique mobile impact, not by web application standards. |
| Rule-7.17 | Credential leakage findings must include working exploitation proof (e.g., extracted token used to call an authenticated API). |
| Rule-5.03 | Android findings must specify the minimum Android API level where the vulnerability is exploitable. |

## 9. References

[^1]: OWASP Mobile Security Testing Guide — "Android Testing Guide". https://owasp.org/www-project-mobile-security-testing-guide/. Accessed 2026-07-06.
[^2]: Frida Documentation. https://frida.re/docs/home/. Accessed 2026-07-06.
[^3]: apktool Official Documentation. https://apktool.org/docs/. Accessed 2026-07-06.
[^4]: jadx GitHub Repository — "Dex to Java decompiler". https://github.com/skylot/jadx. Accessed 2026-07-06.
[^5]: objection Documentation — "Runtime Mobile Exploration". https://github.com/sensepost/objection. Accessed 2026-07-06.
[^6]: Burp Suite Documentation — "Mobile Testing". https://portswigger.net/burp/documentation/desktop/mobile. Accessed 2026-07-06.
[^7]: OWASP Mobile Top 10. https://owasp.org/www-project-mobile-top-10/. Accessed 2026-07-06.
[^apktool]: apktool Official Site. https://apktool.org/. Accessed 2026-07-06.
[^jadx]: jadx GitHub Repository. https://github.com/skylot/jadx. Accessed 2026-07-06.
[^frida]: Frida Official Site. https://frida.re/. Accessed 2026-07-06.
[^objection]: objection GitHub Repository. https://github.com/sensepost/objection. Accessed 2026-07-06.
[^burp]: PortSwigger Burp Suite. https://portswigger.net/burp. Accessed 2026-07-06.
[^adb]: Android Debug Bridge Documentation. https://developer.android.com/studio/command-line/adb. Accessed 2026-07-06.
[^dex2jar]: dex2jar GitHub Repository. https://github.com/pxb1988/dex2jar. Accessed 2026-07-06.
[^Rule-6.18]: Internal Rule 6.18: "MOBILE = DIFFERENT ATTACK SURFACE. Mobile findings are evaluated in the context of mobile threat models, not web application standards. Mobile-specific findings include exported components, insecure WebViews, local data storage, SSL pinning bypass, debug flags, and backup vulnerabilities."
