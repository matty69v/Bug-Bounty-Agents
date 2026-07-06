# AWS IAM Policy Misconfiguration Hunting

**Category:** Cloud Security
**Sub-Category (if any):** AWS IAM
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Read-only AWS IAM access (or the AWS account/role under test), permission to run `iam:SimulatePrincipalPolicy`, `iam:GetPolicy`, `iam:List*`, `s3:GetBucketPolicy`, and `sts:AssumeRole` on in-scope resources.
- Legal note: Do not attempt to modify IAM policies or assume roles without explicit written authorization. Simulation and read-only enumeration only, unless exploitation is specifically authorized.[^Rule-7.17]

## 2. Overview
AWS IAM misconfigurations remain the most common vector for cloud compromise. Over-permissive policies (e.g., `Action: "*"` on a resource), S3 bucket policies granting public write/read access, trust policies that allow arbitrary AWS accounts to assume roles, and `iam:PassRole` coupled with `ec2:RunInstances` all enable privilege escalation. This guide covers systematic enumeration of IAM policies, permission simulation to identify effective access, and safe techniques to demonstrate impact. According to the AWS Threat Landscape report, over 60% of cloud breaches involve IAM misconfigurations. Identifying these issues early can prevent credential theft, data exfiltration, and full account takeover.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| AWS CLI | v2.x | `pip install awscli --upgrade` or `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install` | [Link][^aws-cli] |
| aws-vault (optional, for key management) | v6.x | `brew install aws-vault` or download from releases | [Link][^aws-vault] |
| jq | v1.6 | `apt install jq` / `brew install jq` | [Link][^jq] |
| Steampipe (optional, for inventory) | v0.21 | `sudo docker pull turbot/steampipe` | [Link][^steampipe] |

## 4. Step-by-Step Procedure

### 4.1 Enumerate IAM Users, Roles, and Policies

List all IAM users:
```bash
aws iam list-users --output json | jq '.Users[] | {UserName, Arn, CreateDate}'
```

List all IAM roles:
```bash
aws iam list-roles --output json | jq '.Roles[] | {RoleName, Arn, AssumeRolePolicyDocument}'
```

List customer-managed policies:
```bash
aws iam list-policies --scope Local --only-attached --output json | jq '.Policies[] | {PolicyName, Arn}'
```

### 4.2 Identify Over-Permissive Policies

Download and inspect a policy:
```bash
aws iam get-policy-version --policy-arn <POLICY_ARN> --version-id <vID> --output json | jq '.PolicyVersion.Document'
```

Search for wildcard actions or resources:
```bash
POLICY_ARN="arn:aws:iam::ACCOUNT_ID:policy/MyPolicy"
aws iam get-policy-version --policy-arn "$POLICY_ARN" --version-id v1 | jq '.PolicyVersion.Document | .. | select(.Action? == "*")'
```

> **Tip:** A policy with `"Action": "*"` or `"Resource": "*"` is a red flag, but context matters. Check if it's attached to a service role with limited trust scope.

### 4.3 Simulate Permissions for a Given Principal

Use `iam:SimulatePrincipalPolicy` to determine effective permissions:
```bash
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::ACCOUNT_ID:user/testuser" \
  --action-names s3:PutObject s3:GetObject iam:CreateUser ec2:RunInstances \
  --output json | jq '.EvaluationResults[] | {ActionName, EvalDecision, MatchedStatements}'
```

This shows whether the principal is allowed (Allowed) or denied (ExplicitDeny/ImplicitDeny) for each action.

### 4.4 S3 Bucket Policy Abuse

List all S3 buckets and check their policies:
```bash
aws s3api list-buckets --query 'Buckets[*].Name' --output text | tr '\t' '\n' | while read bucket; do
  echo "=== Bucket: $bucket ==="
  aws s3api get-bucket-policy --bucket "$bucket" 2>/dev/null || echo "No policy"
  aws s3api get-public-access-block --bucket "$bucket" 2>/dev/null || echo "No public access block"
done
```

Check for bucket ACLs allowing public write:
```bash
aws s3api get-bucket-acl --bucket TARGET_BUCKET | jq '.Grants[] | {Grantee: .Grantee.DisplayName, Permission: .Permission}'
```

Attempt a safe public read test:
```bash
curl -s -o /dev/null -w "%{http_code}" "https://TARGET_BUCKET.s3.amazonaws.com/"
```

If the bucket allows `s3:GetObject` for `Principal: "*"`, any file can be read.

### 4.5 AssumeRole Escalation

Extract trust policies to identify cross-account role assumptions:
```bash
aws iam get-role --role-name TARGET_ROLE --query 'Role.AssumeRolePolicyDocument' --output json
```

Look for trust policies that allow `"AWS": "arn:aws:iam::OTHER_ACCOUNT:root"` or `"AWS": "*"`.

Safe test (only if authorized):
```bash
aws sts assume-role \
  --role-arn "arn:aws:iam::TARGET_ACCOUNT:role/CompromisedRole" \
  --role-session-name "bounty-test" \
  --duration-seconds 900
```

Capture and verify the temporary credentials:
```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity
```

> **Tip:** If the trust policy specifies `"sts:ExternalId": "some-id"`, you must pass `--external-id` with the correct value.

### 4.6 Privilege Escalation via PassRole

Check for `iam:PassRole` combined with `ec2:RunInstances` or `lambda:CreateFunction`:
```bash
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::ACCOUNT_ID:user/testuser" \
  --action-names iam:PassRole ec2:RunInstances lambda:CreateFunction \
  --output json | jq '.EvaluationResults[]'
```

If both `iam:PassRole` and `ec2:RunInstances` are allowed, you can launch an EC2 instance with an admin role and access its instance metadata:
```bash
# Launch instance with an attached admin role
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t2.micro \
  --iam-instance-profile Name=AdminRole \
  --subnet-id subnet-XXXXX

# SSH and curl metadata
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/AdminRole
```

### 4.7 Cross-Account Access Testing

Enumerate roles you can assume from your current account:
```bash
aws iam list-roles | jq '.Roles[].AssumeRolePolicyDocument' | grep -B5 '"AWS":'
```

If a role trusts your account, attempt the assumption and validate:
```bash
aws sts assume-role \
  --role-arn "arn:aws:iam::VICTIM_ACCOUNT:role/ExternalRole" \
  --role-session-name "cross-account-test"
```

## 5. Verification & Validation

Confirm success:

```bash
# After assuming a role, verify identity
aws sts get-caller-identity
# Expected: Arn includes the assumed role ARN

# Test read permission on a target S3 bucket
aws s3 ls s3://TARGET_BUCKET/ --no-sign-request 2>&1

# Check if policy simulation reveals critical actions
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::ACCOUNT_ID:role/VulnerableRole" \
  --action-names "iam:*" "s3:*" "ec2:*" "lambda:*" \
  --output json | jq '.EvaluationResults[] | select(.EvalDecision == "allowed") | .ActionName'
```

**Valid findings must include:**
- The exact policy document showing the misconfiguration.
- A demonstration of the effective permission (read a file, list a bucket, etc.).
- Screenshots or CLI output showing the privilege boundary crossed.

## 6. Impact Assessment

**CWE:** CWE-268 (Privilege Chaining), CWE-732 (Incorrect Permission Assignment for Critical Resource), CWE-862 (Missing Authorization).

**CVSS v3.1 estimates:**
- Over-permissive IAM policy: **8.6 (High)** — AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N
- S3 bucket with public write: **9.1 (Critical)** — AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N
- AssumeRole from untrusted account: **9.9 (Critical)** — AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H

**Real-world consequences:** Capital One data breach (2019) — SSRF + IAM role metadata led to 100M+ records exposed. Multiple AWS environments compromised via over-permissive PassRole enabling EC2 instance takeover.

## 7. Mitigation & Defense Recommendations

**Short-term:**
- Replace wildcard `Action: "*"` with explicit action lists using least privilege.
- Enable S3 Block Public Access at the account level.
- Review and tighten all trust policies — never allow `"AWS": "*"`.
- Use `aws:SourceArn` and `aws:SourceAccount` condition keys in trust policies.

**Long-term:**
- Implement AWS IAM Access Analyzer to identify external access.
- Use AWS Organizations SCPs to enforce maximum permission boundaries.
- Deploy AWS Config rules to detect over-permissive policies automatically.
- Rotate all IAM keys regularly; prefer IAM roles over long-lived access keys.
- Enable AWS CloudTrail and monitor `PassRole`, `AssumeRole`, and `PutBucketPolicy` events.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-7.17 | Credential leaks and privilege escalation findings require working exploitation proof (screenshots or CLI output). A policy listing alone is insufficient. |
| Rule-4.29 | Cloud findings referencing an in-scope asset must include the exact ARN. |
| Rule-4.33 | For cross-account access, proof must show that the tester's account is not authorized in the program. |

## 9. References

[^1]: AWS IAM Documentation — "Policies and Permissions". https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html. Accessed 2026-07-06.
[^2]: Rhino Security Labs — "AWS Privilege Escalation Methods". https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/. Accessed 2026-07-06.
[^3]: Hacking The Cloud — "AWS IAM Enumeration". https://hackingthe.cloud/aws/enumeration/iam_enumeration/. Accessed 2026-07-06.
[^4]: Capital One Breach Analysis — "A Deep Dive on the Capital One Breach". https://www.bleepingcomputer.com/news/security/capital-one-data-breach-exposes-106m-customer-records/. Accessed 2026-07-06.
[^aws-cli]: AWS CLI Official Documentation. https://aws.amazon.com/cli/. Accessed 2026-07-06.
[^aws-vault]: aws-vault GitHub Repository. https://github.com/99designs/aws-vault. Accessed 2026-07-06.
[^jq]: jq Official Site. https://jqlang.org/. Accessed 2026-07-06.
[^steampipe]: Steampipe — "AWS IAM Compliance". https://steampipe.io/docs/guides/aws-iam-compliance. Accessed 2026-07-06.
[^Rule-7.17]: Internal Rule 7.17: "All credential exposure and privilege escalation reports must include a working demonstration of impact (exploit proof). Listings or policy dumps without exploitation context are out of scope."
