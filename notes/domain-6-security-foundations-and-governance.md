# Domain 6: Security Foundations and Governance (14%)

This domain covers the organization around the workloads: how accounts are structured and fenced with organization policies, how the same hardened resources are deployed everywhere, and how compliance is measured and proven. Questions describe the result a company wants, and the verb in the stem ("prevent", "deploy", "detect", "prove") usually tells you which layer the answer comes from.

## 6.1 Develop a strategy to centrally deploy and manage AWS accounts

- **The account is the strongest boundary.** Cross-account access is denied until both sides agree, so "limit the blast radius" or "isolate the security tooling" starts with a separate account.
- **Reference OU layout:**

| OU        | Contains                                                                                                                                             | Notes                                            |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Security  | **Log-archive** account (org CloudTrail, Config history, flow logs) and **audit / security-tooling** account (delegated admin for security services) | No workloads in either                           |
| Workloads | Prod and SDLC child OUs                                                                                                                              | Production-only guardrails attach at the OU      |
| Sandbox   | Experiment accounts                                                                                                                                  | Tightest SCPs: Region, service, and spend limits |
| Suspended | Quarantined or retired accounts                                                                                                                      | Moving an account here applies a near-total deny |

- **Design OUs around policy needs, not the org chart.** Org CloudTrail logs go to log-archive, never the management account.
- **Management account:**
  - **No SCP applies to it**, and it controls billing and the organization itself. Run no workloads there and allow almost no human access.
  - Move security services out with **trusted access plus delegated administrator**, usually to the audit account. GuardDuty, Security Hub, Config, Macie, Inspector, Detective, Access Analyzer, and Firewall Manager all support this.
- **Organization trail:** covers every account, and member accounts can see it but cannot change or delete it. Back it up with an SCP denying `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail`.
- **SCP facts:**
  - SCPs never grant.
  - They bind every principal in member accounts, **including the member root user**.
  - Effective permission is the intersection of every SCP from the root down to the account.
- **SCP guardrail patterns:** Region deny on `aws:RequestedRegion` (exempting global services), root-user deny via `aws:PrincipalArn`, denying the calls that disable CloudTrail, GuardDuty, or the Config recorder, denying `organizations:LeaveOrganization`, and denying `s3:PutObject` without the expected encryption header.
- **Deny-list vs allow-list:** most organizations keep `FullAWSAccess` and add targeted denies. An allow-list is tighter but brittle, and suits sandboxes and regulated enclaves.
- **RCPs:**
  - RCPs limit what **any caller**, including outsiders, can do to your resources. That covers the gap SCPs leave, because an external attacker is not one of your principals.
  - They apply to a defined set of services, including S3, STS, KMS, SQS, and Secrets Manager. They never grant and do not apply to the management account.
  - The standard use is a perimeter that denies access unless `aws:PrincipalOrgID` matches, so a mistaken `Principal: "*"` grant still cannot expose data.
- **Declarative policies** lock a service setting at the account level (for example, blocking public AMI or EBS snapshot sharing) so member admins cannot change it. **AI services opt-out policies** stop content being used to improve AWS AI services.

| Requirement verb                                      | Control               |
| ----------------------------------------------------- | --------------------- |
| Prevent _your principals_ from doing X                | SCP                   |
| Prevent _anyone_ reaching your resources from outside | RCP                   |
| Lock a service configuration org-wide                 | Declarative policy    |
| Detect, report, or remediate existing resources       | AWS Config (Task 6.3) |

- **Trap:** a permissions boundary is a per-principal, per-account control. It is never the answer to an organization-wide requirement.
- **Control Tower** runs Organizations, Identity Center, CloudTrail, and Config as a managed landing zone. It creates the Security OU with log-archive and audit accounts, and it can enroll existing accounts.
  - **Preventive controls** are SCPs.
  - **Detective controls** are Config rules.
  - **Proactive controls** are CloudFormation hooks that check resources before they are provisioned.
  - **Account Factory** creates new accounts that start out enrolled and governed.
- **Identity:** Identity Center permission sets for the workforce (no per-account IAM users); **centralized root access management** to remove member root passwords; MFA, sealed storage, alarms, and rotation for any root credential that remains.

📖 Full lesson: [AWS Organizations, SCPs, and Control Tower: Multi-Account Security Strategy](https://www.savemycert.com/revision/aws-security-specialty/aws-organizations-multi-account-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 6.2 Implement a secure and consistent deployment strategy for cloud resources

- **Treat templates as security artifacts:**
  - They live in Git, are reviewed in pull requests, keep a history of every change, and can be rolled back.
  - **Drift detection** marks resources `IN_SYNC`, `MODIFIED`, or `DELETED`. It shows _what_ changed, and CloudTrail shows _who_ changed it.
  - Drift on a security stack (a wider trust policy, an extra ingress rule) may be an incident.
- **Protecting deployed security resources:**

| Mechanism                             | Scope               | Protects against                                                                                         |
| ------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------- |
| Stack policy                          | Stack updates       | A routine update replacing the trail, log bucket, or audit roles (deny `Update:*`; override temporarily) |
| `DeletionPolicy: Retain` / `Snapshot` | One resource        | Losing evidence when the stack is deleted                                                                |
| `UpdateReplacePolicy`                 | One resource        | Losing it when an update forces replacement                                                              |
| Termination protection                | Whole stack         | Deleting the stack                                                                                       |
| Service role                          | Deployment identity | Deployers holding resource permissions (they need only CloudFormation access plus `iam:PassRole`)        |

- **StackSet permission models:**
  - **Self-managed:** you build an admin role and an `AWSCloudFormationStackSetExecutionRole` in every target account. It works outside an organization, but each missing role means a failed stack instance.
  - **Service-managed:** Organizations trusted access, OU targets, and **automatic deployment** to accounts that join later. It also supports a delegated administrator.
  - Cue: "every current _and future_ account" means service-managed StackSets with auto-deployment.
- **Checking templates before deployment:**
  - **cfn-lint** checks whether the template is valid CloudFormation.
  - **CloudFormation Guard** checks whether the template is allowed, with policy-as-code rules that fail the build (unencrypted bucket, port 22 open to the world, `"Action": "*"`).
  - **cdk-nag** does the same job for CDK output.
  - **Change sets** are the human approval gate for production.
  - Run lint and Guard on every commit, and review change sets before production applies.
- **Secrets in templates:**
  - Plaintext in a template is always wrong.
  - **`NoEcho` only masks the value on display.** It encrypts nothing, and a default value in the template is still exposed.
  - Use **dynamic references**: `{{resolve:secretsmanager:...}}` (preferred for credentials because it supports rotation) or `{{resolve:ssm-secure:...}}`.
  - RDS can keep its master password in Secrets Manager, so no human ever supplies it.
- **Sharing and central enforcement:**

| Mechanism                   | Standardizes                                               | Who starts it                         | Trigger                                                              |
| --------------------------- | ---------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------- |
| StackSets (service-managed) | A stack in every target account                            | Central admin pushes it               | "Same baseline in every current and future account"                  |
| Service Catalog             | Approved products                                          | End user, self-service                | "Launch approved stacks without the underlying permissions"          |
| Account Factory             | The account itself                                         | Central admin or requester            | "Compliant new accounts"                                             |
| Firewall Manager            | WAF, security groups, Shield Advanced, Network Firewall    | Central policy, continuously enforced | "WAF rules enforced on all ALBs, new accounts included"              |
| AWS RAM                     | Live resources (subnets, Transit Gateways, Resolver rules) | Owning account                        | "Workload accounts use central network resources they cannot change" |

- **Service Catalog launch constraint:** the product launches under a launch role, so users need only Service Catalog permissions. Template constraints limit the parameter values users can choose. Account Factory is built on Service Catalog, and Terraform products are supported.
- **Tags** drive cost allocation, ABAC, and audit scope. Tag policies standardize, report, and can block noncompliant tagging; bake required tags into templates and products; `required-tags` catches the rest.
- **Pipelines:** one cross-account deploy role per environment trusting only the pipeline, OIDC for external CI instead of stored keys, manual approval on production change sets, and the same immutable artifact that was reviewed.
- **Troubleshooting:**
  - A StackSet that fails in one account usually has a missing or untrusted execution role (self-managed), or an SCP on that OU capping the role. CloudTrail `errorCode` shows the blocked call.
  - For drift on the Config recorder, re-apply the template, find the actor in CloudTrail, and add an SCP so the change cannot happen again.

📖 Full lesson: [Secure IaC Deployment: CloudFormation, StackSets, and Service Catalog](https://www.savemycert.com/revision/aws-security-specialty/aws-secure-deployment-strategy-iac/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 6.3 Evaluate the compliance of AWS resources

- **Config basics:** the **recorder** emits a configuration item when a recorded resource changes; the **delivery channel** sends history and snapshots to S3 (and optionally SNS).
- **Stopped recorder:**
  - Change-triggered rules go silent, and the timeline has a gap that **can never be backfilled**.
  - Periodic rules keep running, so the setup still looks healthy.
- **Rule types:** managed rules (`restricted-ssh`, `required-tags`, `rds-storage-encrypted`), Lambda-backed custom rules (you own the code), and custom policy rules in Guard syntax (no Lambda).
- **Rule triggers:** configuration change, periodic, or both. Checks with no resource event behind them, such as credential age, must be periodic.
- **Remediation:**
  - A Config rule linked to an **SSM Automation runbook** (`AWSConfigRemediation-*`, `AWS-DisablePublicAccessForSecurityGroup`, or your own), run under an **AutomationAssumeRole** that trusts Systems Manager and holds the permissions the fix needs.
  - It can be automatic (with retries) or manual. Add an `aws:approve` step for risky fixes.
  - Compliance-change events go to EventBridge and then to SNS or ticketing.
  - Some things cannot be fixed in place, such as an unencrypted RDS instance. Those get a ticket, not a runbook.
- **Scale:**
  - **Conformance packs** bundle rules (and remediations) into one YAML unit, can be deployed org-wide from a delegated admin, and report a compliance score.
  - An **aggregator** gives one read-only view across accounts and Regions. In organization mode it collects from every account automatically; in individual-account mode each source account must authorize it.
- **Config vs CloudTrail:**
  - Config records **state**: "was this security group compliant on the audit date?"
  - CloudTrail records **events**: "who opened it?"
  - The Config timeline links each change to the CloudTrail events behind it.

| Service                | Question it answers                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| AWS Config             | Is this resource compliant now, or on a past date, and can it be fixed automatically?     |
| Security Hub standards | What share of FSBP, CIS, PCI DSS, or NIST 800-53 controls pass, per account and org-wide? |
| Audit Manager          | Where is the organized evidence, mapped to framework controls, for _our_ auditor?         |
| AWS Artifact           | Where are _AWS's own_ SOC, PCI, and ISO reports and agreements?                           |
| Well-Architected Tool  | How does this workload compare with the Security Pillar best practices?                   |

- **Security Hub:**
  - The security score is the percentage of enabled controls that pass.
  - **Most controls run on Config rules**, so a stopped recorder lowers Security Hub scores too.
  - Automation rules suppress accepted risks or raise severity (suppressed is not deleted).
- **Audit Manager vs Artifact:** these are deliberately offered as distractors for each other.
  - Audit Manager gathers Config results, Security Hub findings, CloudTrail activity, and API snapshots into daily evidence folders for an assessment.
  - Artifact gives you the provider side of the shared responsibility model.
- **Access reviews:** Access Analyzer **unused-access findings** (continuous), the credential report (key age, MFA), and access advisor last-accessed data. Trusted Advisor security checks are advisory only.
- **Troubleshooting:**
  - Rules not evaluating: the recorder is stopped or not recording that resource type, the rule scope is too narrow, or a Lambda rule lacks invoke permission or is crashing.
  - Remediation not firing: the remediation is set to manual, the AutomationAssumeRole is missing permissions or trust, the rule was never linked to a remediation, or the retries ran out.
  - Aggregator missing accounts: a source account never authorized it, or organization trusted access or the service-linked role is missing.
  - Conformance pack failing in member accounts: the recorder is off, the service-linked roles are missing, or a referenced Lambda does not exist in that account.

📖 Full lesson: [Evaluating AWS Resource Compliance: Config, Security Hub, Audit Manager](https://www.savemycert.com/revision/aws-security-specialty/aws-compliance-evaluation-config-audit/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
