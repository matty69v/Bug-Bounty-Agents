## Summary

Insecure Direct Object Reference (IDOR) occurs when an application exposes a direct reference to an internal object -- a user ID, file path, invoice number, or database key -- and fails to verify the requester's authorization. One IDOR lets you read another user's private data. A chain of IDORs lets you escalate from read access to full administrative control. You do not find IDORs by looking at obvious endpoints. You find them by parameter mining, UUID pattern analysis, and cross-referencing leaked identifiers across responses.

## Attacker Mindset

*"I found one IDOR. I can read user number 1337's profile by changing `?user_id=1337` to `?user_id=1338`. But that only gives me email addresses and names. I need more. Every response contains clues to the next IDOR. The profile response includes a `document_id` field. The document download endpoint takes `?doc=UUID`. I try UUIDs from other users. That works too. The document is a config file with an API key for the admin panel. The admin panel has an IDOR that lists all users with their roles. I change a user's role to admin. I now control an admin account. I started with read access to one profile. I ended with full platform admin. I never needed to break authentication."*

You adopt a systematic approach. You probe every numeric parameter, every UUID, every hash, and every filename. You look for patterns in generated identifiers. Sequential UUIDs, timestamp-based IDs, hash fragments that encode user type or role. You build a map: this endpoint returns that identifier, and that identifier works on another endpoint.

## Impact Amplification Strategy

1. **Parameter mining.** You identify every parameter the application accepts. You use parameter discovery tools, analyze JavaScript files for hidden API calls, and review Swagger docs. You find parameters like `?org_id=`, `?workspace=`, `?team=`, `?scope=`, `?folder=`, `?version=`. Each parameter is a potential IDOR vector.

2. **UUID pattern analysis.** You collect multiple UUIDs and analyze their structure. V1 UUIDs encode timestamp and MAC address. You predict future or past UUIDs. Some applications use UUIDs as opaque tokens but generate them sequentially from a counter. You enumerate valid UUIDs by incrementing the counter.

3. **Response cross-referencing.** You call endpoint A with user X's ID and receive a response containing resource IDs. You feed those resource IDs into endpoint B. Endpoint B returns file paths. You access those file paths through endpoint C which lacks directory traversal protection. You move from user data to server filesystem access.

4. **File upload IDOR.** You upload a file as user A. The response includes a file URL with a predictable path like `/uploads/user_1337_1.pdf`. You change the path to `/uploads/user_1338_1.pdf` and download other users' uploaded files. If the upload endpoint accepts a filename parameter, you set the filename to `../../config/database.yml`. The application saves your file to the config directory. You overwrite configuration files.

5. **Webhook/SSRF chaining.** You find an IDOR on a webhook configuration endpoint. You change another user's webhook URL to your server. When that user receives a notification, the webhook fires and sends their data to your server. You never need to access their account directly.

## Attack Chain

**Step 1: Discover the first IDOR**

```
GET /api/v2/users/profile?user_id=1337 HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
```

Response includes user 1337's data. Change to `user_id=1338`:

```
GET /api/v2/users/profile?user_id=1338 HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
```

You receive user 1338's full profile. The first IDOR gives you email, phone, and address for any user.

**Step 2: Mine for additional parameters**

Review the profile response. It includes `"document_bucket": "https://storage.target.com/docs/org-42/"`. Probe for an organization parameter:

```
GET /api/v2/orgs/documents?org_id=42 HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
```

Response lists all documents in org 42. Change `org_id=43`:

```
GET /api/v2/orgs/documents?org_id=43 HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
```

You access org 43's documents. This includes `db_config.yml`.

**Step 3: Download and analyze documents**

```
GET /api/v2/orgs/documents/download?file=db_config.yml&org_id=43 HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
```

The response contains database credentials. You use these to connect directly to the database.

**Step 4: Escalate to admin control**

Query the database for user roles:

```
SELECT user_id, email, role FROM users WHERE org_id = 43;
```

You find an admin user's session token in the sessions table. Use this token to access the admin panel:

```
GET /admin/users HTTP/1.1
Host: target.com
Authorization: Bearer [admin-session-token]
```

The admin panel has a user management IDOR:

```
POST /admin/users/update-role HTTP/1.1
Host: target.com
Authorization: Bearer [admin-session-token]
Content-Type: application/json

{"user_id": 1338, "role": "admin"}
```

You change user 1338's role to admin. You now have two admin accounts. You delete audit logs to cover your tracks.

**Alternative chain — file upload IDOR to config overwrite:**

```
POST /api/v2/profile/upload HTTP/1.1
Host: target.com
Authorization: Bearer [your-token]
Content-Type: multipart/form-data

file: @malicious_config.yml
filename: ../../config/application.yml
```

The application saves your file to the config directory instead of the uploads directory. The application reloads and reads your modified configuration. You set `admin.emails` to your email address. You trigger a password reset for the admin account. The reset email arrives in your inbox.

## CVSS Vector & Score

**CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N -- 8.6 (High)**

- Network vector, low complexity. The attacker needs a low-privilege account (or sometimes no account if the IDOR is on an unauthenticated endpoint).
- No user interaction required. The attacker directly manipulates parameters.
- Scope changes. The attacker accesses resources outside their authorized scope.
- Confidentiality and integrity are High. Availability is not directly affected.
- The score reaches Critical territory (9.0+) if the IDOR chain leads to RCE or full system compromise.

## Chaining Opportunities

**Chain with Mass Assignment:** The IDOR gives you access to an object you should not see. The update endpoint for that object uses mass assignment. You modify fields that should be read-only. Change `is_verified: true` on a user account you created. Bypass email verification.

**Chain with CSRF:** You find an IDOR on a POST endpoint that changes email settings. You combine it with a CSRF on the same endpoint. Victim visits your page. Their browser makes the request using their session. You change their notification email to your address without needing their session token at all.

**Chain with XSS:** You access another user's profile settings through an IDOR. Their profile contains a stored XSS payload in the `display_name` field. Every time an admin views that user's profile, the XSS executes. You capture the admin's session. The IDOR lets you find the right user to inject the XSS payload.

**Chain with Insecure Deserialization:** The IDOR lets you download serialized objects (Java, PHP, Python pickle) from an object store. The application deserializes these objects without validation. You upload a malicious serialized object through the IDOR on the upload endpoint. When the application deserializes your object, you achieve RCE.

**Chain with Privilege Escalation:** The IDOR on the user profile endpoint reveals a `vault_key` field for admin users. You collect vault keys for all admins. The vault endpoint decrypts secrets using a vault key. You use an admin's vault key to decrypt their API tokens for third-party services (AWS, Stripe, GitHub). You pivot from the web application to cloud infrastructure.

## Report Template

**Title:** IDOR Chain — Read Access to Admin Privilege Escalation via [ENDPOINTS]

**Severity:** High (CVSS 8.6)

**Description:** The application uses direct object references without proper authorization checks. Multiple IDOR vulnerabilities chain together to allow a low-privilege user to escalate to full administrative control.

**Vulnerability 1:** [ENDPOINT] exposes user data via [PARAMETER]. An attacker can enumerate [PARAMETER] values to access any user's profile.

**Vulnerability 2:** [ENDPOINT] exposes documents via [PARAMETER]. The [FIELD] from Vulnerability 1 maps directly to this endpoint. An attacker accesses all documents for any organization.

**Vulnerability 3:** [ENDPOINT] allows file upload with a user-controlled filename. Directory traversal in the filename parameter writes files to arbitrary directories. An attacker overwrites configuration files to escalate privileges.

**Steps to Reproduce:**

1. Call `GET [ENDPOINT]?[PARAMETER]=[VALUE]` to access user data
2. Extract the [NEXT_PARAMETER] from the response
3. Call `GET [NEXT_ENDPOINT]?[NEXT_PARAMETER]=[EXTRACTED_VALUE]` to access documents
4. Extract database credentials or API keys from documents
5. Use extracted credentials to access the admin panel or database directly

**Impact:** A low-privilege attacker reads any user's private data, accesses internal documents including credentials, escalates to administrative privileges, and potentially compromises the underlying infrastructure.

**Remediation:** Implement server-side authorization checks for every object access. Use indirect object references (opaque tokens mapped to internal IDs server-side). Validate that the authenticated user has permission to access the requested object at every endpoint, not just the first one in the chain.

## Business Risk

An IDOR chain does not require sophisticated exploit techniques or zero-day knowledge. It requires systematic exploration of the application's parameter space. The attacker escalates from a low-privilege account to full administrative control using only the application's own functionality.

Business impact includes complete exposure of all user data (PII, payment history, private messages), manipulation of user accounts and permissions, access to internal infrastructure credentials, and the ability to delete or modify any resource in the system. Regulatory fines under GDPR Article 32 for inadequate access controls reach 2% of annual global revenue. Customer trust erosion from a data breach affects retention and acquisition for 12-18 months post-incident. The cost of remediation includes auditing every object access endpoint for authorization, implementing a centralized authorization layer, and retrofitting indirect object references across the entire application.
