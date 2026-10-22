# Domain 4: Identity and Access Management (20%)

This is the heaviest domain on SCS-C03. It splits cleanly in two: authentication (proving who a principal is and handing it short-lived credentials) and authorization (deciding what that principal may do once every policy layer has been evaluated). Expect long stems that give you several policies and ask why a request was allowed or denied.

## 4.1 Design, implement, and troubleshoot authentication strategies

- **MFA strength:** FIDO2 security keys and passkeys are phishing-resistant because the credential is bound to the origin. TOTP apps can be relayed by a proxy login page. Prefer FIDO2 for privileged humans, and register a backup device.
- **Enforcing MFA with policy:** use an explicit `Deny` on `*` when `aws:MultiFactorAuthPresent` is false, with the **`BoolIfExists`** operator.
  - Requests signed with long-term access keys do not carry the key at all, so `BoolIfExists` treats them as a match and denies them.
  - Plain `Bool` quietly lets access-key traffic through. That is the trap.
  - Exempt only the calls needed to enroll a device (`NotAction`), and add `aws:MultiFactorAuthAge` to force re-authentication for sensitive actions.
- **Root user:** MFA, no access keys, a monitored group mailbox, and root only for root-only tasks (closing the account, recovering from a bucket or queue policy that locks everyone out).
- **Centralized root access management** (Organizations): removes member-account root credentials altogether. The management account or a delegated admin opens short-lived, task-scoped root sessions when a root-only action is needed. Cue: "many member accounts, too many root MFA devices to track."
- **Break-glass:** sealed credentials, an alarm on any use (root sign-in events from CloudTrail), and rotation after use.
- **Eliminate long-term keys.** Humans federate, EC2 uses instance profiles (require IMDSv2), ECS uses task roles, CI uses OIDC, and on-premises servers use **IAM Roles Anywhere** (a CA registered as a trust anchor, X.509 client certificate exchanged for role credentials).
- **Auditing the keys that remain:**
  - **Credential report:** account-wide CSV of password, key, and MFA age and status.
  - **Access key last used:** confirms a key is idle before you switch it off.
  - **Safe rotation order:** create key 2, deploy it, confirm key 1 is idle, deactivate key 1, watch, then delete. Deactivation can be undone; deletion cannot.

| STS API                     | Caller brings                  | Use it for                                                             |
| --------------------------- | ------------------------------ | ---------------------------------------------------------------------- |
| `AssumeRole`                | Existing AWS credentials       | Cross-account access, privilege switching, vendors with an external ID |
| `AssumeRoleWithSAML`        | SAML 2.0 assertion             | Direct workforce federation into IAM                                   |
| `AssumeRoleWithWebIdentity` | OIDC token                     | GitHub Actions and other CI, mobile apps, Kubernetes service accounts  |
| `GetSessionToken`           | IAM user keys plus an MFA code | Getting an MFA-bearing session so MFA-gated calls work                 |
| `GetFederationToken`        | IAM user acting as a broker    | Legacy custom identity brokers                                         |

- **Session limits stated in the lesson:**
  - `AssumeRole` defaults to 1 hour and can go up to the role's maximum (at most 12 hours).
  - **Role chaining is capped at 1 hour.**
  - `GetSessionToken`: 12 hours by default for an IAM user, 36 hours at most. Root is limited to 1 hour.
- **Session policies** can only narrow a role's permissions. **Session tags** feed `aws:PrincipalTag` for ABAC and can be marked transitive so they survive role chaining.
- **Trust policy = who may become the role.** Conditions live here: `sts:ExternalId`, MFA, and source conditions for service principals.
- **Confused deputy with a vendor:** the vendor gives each customer a unique external ID and never lets customers set it. Your trust policy requires it with `StringEquals`. The external ID is a binding, not a secret.
- **Workforce identity:**
  - **IAM Identity Center** is the default for many accounts. A permission set becomes a role in each assigned account; an external IdP connects over SAML for sign-in and SCIM for provisioning, so a user disabled at the IdP loses AWS access too.
  - **Direct SAML to IAM** is for legacy setups, single accounts, or brokers that must call STS themselves.
- **OIDC for CI:** condition the trust policy on the token's `aud` and `sub` claims. A loose `sub` lets any repository on the platform assume the role.
- **Cognito:**
  - A **user pool** signs users in and issues ID, access, and refresh tokens, but grants no AWS access.
  - An **identity pool** swaps a token for temporary AWS credentials. The enhanced flow is the default. The basic flow, where the client names the role, is off by default and has a larger attack surface.
- **Presigned S3 URLs** act as the signer until they expire, and never last longer than the credentials that signed them.

**Troubleshooting:**

- **`AssumeRole` AccessDenied has two sides to check.** The caller's identity policy must allow `sts:AssumeRole` on the role ARN (with no SCP or boundary blocking it), and the trust policy must name the caller and have every condition met. The usual culprits are a missing or wrong external ID, or an MFA condition on a session that was created without MFA.
- **SAML and OIDC failures:**
  - The assertion maps to no role ARN.
  - The issuer or audience does not match.
  - IdP clock drift makes a fresh assertion look expired.
  - The requested session duration is longer than the role's maximum.
- **Error codes:** `InvalidClientTokenId` means AWS does not recognize the credentials (for example, a deactivated key). `ExpiredToken` means the session has ended, so re-authenticate.

📖 Full lesson: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 4.2 Design, implement, and troubleshoot authorization strategies

- **Evaluation order:**
  1. An explicit deny in any applicable policy ends the evaluation.
  2. SCPs must allow the action.
  3. RCPs must allow it.
  4. The resource-based policy is checked.
  5. Identity-based policies are checked.
  6. The permissions boundary must include the action.
  7. The session policy must include it.
  - Anything never allowed stays implicitly denied.
- **Grants come only from identity-based and resource-based policies.** SCPs, RCPs, boundaries, and session policies are ceilings. An answer option claiming one of them "grants" access is wrong.

| Policy type          | Attached to                                             | Grants?                      | Pick it when                                               |
| -------------------- | ------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------- |
| Identity-based       | User, group, role                                       | Yes                          | Everyday permissions                                       |
| Resource-based       | Bucket, key, queue, topic, secret, function, role trust | Yes, including cross-account | Access that travels with the resource                      |
| Permissions boundary | User or role                                            | No                           | Capping what delegated admins can create                   |
| SCP / RCP            | Root, OU, account                                       | No                           | Org-wide ceiling on principals (SCP) or on resources (RCP) |
| Session policy       | Passed at assume time                                   | No                           | Handing out a broad role in narrowed form                  |

- **Same account: an allow in either the identity policy or the resource policy is enough. Cross-account: both must allow.** "Works in one account, fails from another" almost always means the resource policy is missing its grant.
  - Granting another account's root principal delegates to that account's admins, who must still give their principals identity-policy allows.
  - EC2 instances and DynamoDB tables have no resource policy, so cross-account access to them has to go through an assumed role in the owning account.
- **Delegated administration:** allow `iam:CreateRole` and `iam:AttachRolePolicy` only when `iam:PermissionsBoundary` equals the approved boundary. Teams can create roles themselves, but none of them can exceed the ceiling.
- **Policy grammar traps:**
  - `NotAction` with `Allow` grants everything except the listed actions. It is safe inside a `Deny`.
  - `NotPrincipal` with `Deny` is brittle. Prefer a condition on `aws:PrincipalArn`.
  - `StringEquals` is exact and case-sensitive. `StringLike` accepts wildcards, and a wildcard that is too broad is itself a finding.
  - `Null` checks whether a key is present. `aws:TokenIssueTime` being null identifies long-term credentials.
  - **`ForAllValues` is true when the key is missing or empty.** Add a `Null` check whenever it appears in an `Allow`. `ForAnyValue` needs at least one value to match.
- **Security condition keys:**

| Key                                   | Stops                                                                              |
| ------------------------------------- | ---------------------------------------------------------------------------------- |
| `aws:PrincipalOrgID`                  | Principals from outside your organization reaching a resource                      |
| `aws:SourceArn` / `aws:SourceAccount` | Service-principal confused deputy (SNS, S3, EventBridge acting for someone else)   |
| `aws:SourceVpce`                      | Requests that did not arrive through your VPC endpoint                             |
| `aws:SourceIp`                        | Unknown public IPs (it does not match traffic that arrives through a VPC endpoint) |
| `aws:SecureTransport`                 | Plain HTTP                                                                         |
| `aws:CalledVia`                       | Direct use of a permission meant only through a service such as Athena             |

- **ABAC vs RBAC:**
  - With ABAC, one policy compares `aws:ResourceTag/<key>` with `${aws:PrincipalTag/<key>}`, and new projects need tags rather than policy edits. It only works if tagging APIs and session tags are tightly controlled, or users can retag their way into access.
  - RBAC fits job functions that differ in structure, services without tag-based authorization, and coarse Identity Center access.
  - Most real designs combine them.
- **S3 specifics:**
  - With ACLs disabled, the bucket policy is the only authorization surface.
  - **Block Public Access overrides any public grant.**
  - Access points give each consumer its own policy.
- **KMS specific:** the key policy is the root of trust. IAM policies do nothing for a key unless its key policy enables IAM.
- **Least-privilege tooling:**
  - **IAM Access Analyzer:** external-access findings (resources shared outside your zone of trust), unused-access findings, policy generation from CloudTrail activity, and policy validation before deployment.
  - **Policy simulator:** tests a decision without making a real call.
- **AccessDenied triage, in order:**
  1. Identify the principal, action, and resource from CloudTrail.
  2. Look for explicit denies in SCPs, RCPs, resource policies, and boundaries.
  3. For cross-account calls, confirm both sides allow.
  4. Check that the boundary and session policy include the action.
  5. Check conditions: VPC endpoint, encryption context, MFA, tags, HTTPS.
  6. Decode encoded failure messages with `sts:DecodeAuthorizationMessage`, then confirm the fix in the simulator.
- **Amazon Verified Permissions** (named in the exam guide) handles fine-grained authorization inside your own application using Cedar policies. It does not replace IAM for AWS API calls.

📖 Full lesson: [IAM Policy Evaluation and Authorization Strategies on AWS](https://www.savemycert.com/revision/aws-security-specialty/aws-iam-policy-evaluation-authorization/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
