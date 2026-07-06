# Subdomain Takeover -- DNS to Cloud Account Compromise

## Summary

You take over an organization's subdomain by claiming an unlinked cloud resource (S3 bucket, CloudFront distribution, Azure CDN, Heroku app) that the domain's CNAME record still points to. Once you claim the resource, you serve arbitrary content on the organization's trusted subdomain. This breaks the same-origin trust model, enables session theft, credential harvesting, and complete brand impersonation.

## Attacker Mindset

You scan thousands of targets. You look for dangling DNS records -- CNAMEs pointing to services that no longer exist or that an attacker can register. Your thinking: "This CNAME points to `myapp.s3.amazonaws.com` but the bucket `myapp` does not exist. AWS lets anyone create that bucket. I verify the bucket is unclaimed. I register it. I now control this subdomain. The company cannot take it back without my cooperation."

You focus on high-value targets: login subdomains (`login.target.com`), API subdomains (`api.target.com`), SSO subdomains (`sso.target.com`), and admin portals (`admin.target.com`). You prioritize targets that process authentication or handle sensitive data because those give you the highest impact per takeover.

## Impact Amplification Strategy

A subdomain takeover alone is a placeholder for impact. The impact depends entirely on what you serve. Amplify the impact by:

- **Phishing page**: Clone the login page of `login.target.com`. Victims enter credentials. You capture them in real time. You redirect to the real login page after capture so the victim never notices.

- **Session cookie theft**: Serve JavaScript that reads `document.cookie` and exfiltrates it to your server via `new Image().src`. Since your page runs on the same origin, you access all cookies including session tokens, OAuth state parameters, and CSRF tokens.

- **Malicious file delivery**: Host a JavaScript file that the parent application loads via a non-SRI script tag. You now execute arbitrary code in the context of every page that includes that script.

- **Bypassing Content Security Policy**: Many CSP policies whitelist entire origins. A subdomain under `*.target.com` inherits CSP trust. You bypass CSP entirely by hosting the payload on a whitelisted origin.

- **OAuth redirect URI hijack**: If the subdomain is registered as an OAuth redirect URI, you intercept authorization codes and exchange them for access tokens. You take over user accounts without ever knowing their password.

## Attack Chain

1. **Discovery**: You run `subfinder -d target.com -o subs.txt` then `nuclei -t takeovers -l subs.txt` to identify candidates. You also manually check with `dig CNAME sso.target.com` to inspect the target directly.

2. **Verification**: You confirm the resource is claimable. For AWS S3, you run `aws s3 ls s3://bucket-name` and confirm it returns a 404. For CloudFront, you check the distribution ID in the CNAME and verify it is disabled or deleted. For Azure, you check the storage account or CDN endpoint status.

3. **Claim**: You create the resource. For S3: `aws s3 mb s3://bucket-name`. For Azure: create the storage account with the matching name. You configure the resource to serve static content. You upload your payload.

4. **Validation**: You visit the subdomain in your browser. It serves your content. You confirm HTTPS works if the parent domain terminates TLS at the load balancer. You verify the origin cookie store is accessible.

5. **Exploitation**: You deploy the phishing page or payload. You monitor incoming traffic. You capture credentials, session tokens, or OAuth codes. You chain the access into deeper cloud compromise.

## CVSS Vector & Score

**CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:L/I:H/A:H -- Score: 8.1 (High)**

- Attack Vector: Network (you trigger remotely)
- Attack Complexity: High (requires unclaimed resource and CNAME to exist; timing-dependent)
- Privileges Required: None
- User Interaction: None
- Scope: Changed (you compromise a resource on a different authorization scope)
- Confidentiality: Low (you capture what users submit to your page)
- Integrity: High (you control what the subdomain serves)
- Availability: High (you can take the page down, serve errors, or deface)

If you serve a session-stealing payload that leads to account takeover, the confidentiality impact rises to High, pushing the score to **9.1 (Critical)**.

## Chaining Opportunities

- **Subdomain takeover + SSRF**: Use the taken subdomain to redirect internal requests. If the application has an SSRF endpoint, make it request `http://login.target.com/steal` where your page exfiltrates internal tokens, cloud metadata, or internal API responses.

- **Subdomain takeover + OAuth misconfiguration**: If the organization registers the subdomain as an OAuth redirect URI, you intercept the `code` parameter in the URL fragment. Exchange it at the token endpoint. You now hold a valid access token for the victim user.

- **Subdomain takeover + CSP bypass**: If the organization's CSP includes `*.target.com` in `script-src`, you host malicious JavaScript. You then find an XSS in the main application that loads your script. The XSS filter does not block it because the script origin is whitelisted.

- **Subdomain takeover + metadata endpoint**: If you take over a subdomain of a cloud-hosted application (e.g., AWS, GCP, Azure), you attempt to serve a page that performs fetch requests to the cloud metadata endpoint (`http://169.254.169.254/latest/meta-data/`). If the application has a server-side proxy that trusts requests from the same origin, you exfiltrate cloud instance credentials.

- **Subdomain takeover + LDAP/ADFS integration**: If the organization's Active Directory Federation Services (ADFS) server's hostname has a dangling CNAME, you take it over and serve a fake ADFS login page. You capture domain credentials and use them to authenticate to internal VPN, email, and corporate applications.

## Report Template

```
**Vulnerability:** Subdomain Takeover on <hostname>

**Target:** <subdomain.target.com>

**Description:**
The CNAME record for <subdomain.target.com> points to <cloud-service-resource> which is not claimed by the organization. An attacker can register this resource and serve arbitrary content on the trusted origin <subdomain.target.com>.

**Steps to Reproduce:**
1. Run: dig CNAME <subdomain.target.com>
   Output: <subdomain.target.com. 300 IN CNAME resource.cloudservice.com.>
2. Verify the resource is unclaimed:
   - AWS S3: aws s3 ls s3://resource-name returns NoSuchBucket
   - CloudFront: distribution is disabled or deleted
3. Claim the resource:
   - aws s3 mb s3://resource-name  (for S3)
4. Upload a test page and access <subdomain.target.com>
5. Confirm the page loads and executes on the target origin.

**Impact:**
- Serve phishing pages on a trusted subdomain
- Steal session cookies via same-origin JavaScript execution
- Host malicious scripts that bypass CSP
- Intercept OAuth redirect flows

**CVSS:** AV:N/AC:H/PR:N/UI:N/S:C/C:L/I:H/A:H (8.1 High)
**Chained CVSS (with session theft):** AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H (9.1 Critical)

**Remediation:**
- Remove or update all dangling CNAME records
- Claim all referenced cloud resources
- Monitor for unused DNS records with automated tools
- Implement CSP with strict-dynamic and nonces to limit script execution
```

## Business Risk

A single dangling CNAME exposes the organization to full brand impersonation, session hijacking, and credential theft. The financial impact includes:

- **Direct fraud**: A phishing page on `login.target.com` captures credentials from 1,000 users in one hour. Average enterprise credential theft costs $4.2M per incident (IBM 2024 Data Breach Report).

- **Account takeover**: Session cookie theft leads to unauthorized access to user accounts. For a SaaS company with 500,000 paying users at $100/month each, a 1% churn from a security incident costs $500,000 in monthly recurring revenue.

- **Reputation damage**: Customers see a defaced or malicious page on the company's domain. Trust erodes. Stock price drops. For publicly traded companies, security incidents correlate with an average 7.5% stock price decline.

- **Regulatory fines**: GDPR fines reach up to 4% of annual global turnover. For a company with $1B revenue, that is $40M. Subdomain takeover that leaks user data triggers GDPR Article 32 violation (failure to secure processing).
