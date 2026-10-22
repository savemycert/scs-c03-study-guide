# SCS-C03 Commonly Confused Services and Concepts

Side-by-side comparisons of the SCS-C03 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Detection](#domain-1-detection)
- [Domain 2: Incident Response](#domain-2-incident-response)
- [Domain 3: Infrastructure Security](#domain-3-infrastructure-security)
- [Domain 4: Identity and Access Management](#domain-4-identity-and-access-management)
- [Domain 5: Data Protection](#domain-5-data-protection)
- [Domain 6: Security Foundations and Governance](#domain-6-security-foundations-and-governance)

## Domain 1: Detection

### GuardDuty vs Inspector vs Macie vs Detective vs Security Hub

|          | GuardDuty                                                         | Inspector                                                 | Macie                          | Detective                                                     | Security Hub                                                 |
| -------- | ----------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------- | ------------------------------------------------------------ |
| Answers  | Is someone acting maliciously?                                    | What is vulnerable or exposed?                            | Where is sensitive data in S3? | What happened, and how far did it spread?                     | What needs attention across the organization?                |
| Input    | CloudTrail, flow logs, DNS (read directly), plus protection plans | Packages on EC2, ECR images, Lambda code and dependencies | Object contents in S3 buckets  | CloudTrail, flow logs, GuardDuty findings in a behavior graph | Findings from the others and partners, plus its own controls |
| Produces | Threat findings                                                   | Vulnerability and reachability findings                   | Sensitive-data findings        | Entity timelines for investigation                            | Aggregated ASFF findings and a security score                |
| Exam cue | "detect compromised credentials, cryptomining, C2"                | "find vulnerable packages"                                | "discover PII in buckets"      | "root cause", "investigate a finding"                         | "single view across accounts and Regions"                    |

**Remember:** GuardDuty finds threats, Inspector finds weaknesses, Macie finds data, Detective explains, and Security Hub collects. Distractors borrow a service from the wrong column.

### Security Hub vs Security Lake

|           | AWS Security Hub                            | Amazon Security Lake                                                            |
| --------- | ------------------------------------------- | ------------------------------------------------------------------------------- |
| Job       | Triage and response on findings             | Storage, normalization, and analytics of raw security data                      |
| Format    | ASFF                                        | OCSF, stored as Parquet on S3                                                   |
| Alerts?   | Yes, findings raise EventBridge events      | No, it never generates findings                                                 |
| Consumers | Analysts, EventBridge rules, custom actions | SIEMs (data-access subscribers), Athena (query-access subscribers)              |
| Exam cue  | "single pane of glass for findings"         | "normalize to an open schema", "feed a third-party SIEM", "long-term retention" |

**Remember:** Security Hub decides what to look at now; Security Lake keeps everything for later. They complement each other, and Security Lake can ingest Security Hub findings.

### CloudTrail vs Config vs CloudWatch

|              | CloudTrail                                                 | AWS Config                                           | CloudWatch                                                 |
| ------------ | ---------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Records      | API calls: who did what, when, from where                  | Resource configuration state and its history         | Metrics, logs, and alarms                                  |
| Security use | Investigation and audit of actions                         | Compliance rules, conformance packs, drift detection | Metric filters, anomaly detection, alarms, dashboards      |
| Speed        | Delivery to S3 lags; not a real-time alert path on its own | Evaluates on change and on schedule                  | Near real time                                             |
| Exam cue     | "who deleted", "prove logs weren't altered"                | "detect misconfiguration", "evaluate compliance"     | "alarm on failed sign-ins", "unusual rise in AccessDenied" |

**Remember:** CloudTrail says who acted, Config says what state resulted, and CloudWatch turns patterns into alarms. CloudTrail sent to CloudWatch Logs with a metric filter joins the first and third.

### Athena vs CloudWatch Logs Insights

|               | Amazon Athena                                               | CloudWatch Logs Insights                  |
| ------------- | ----------------------------------------------------------- | ----------------------------------------- |
| Data location | Logs in S3                                                  | Log groups in CloudWatch Logs             |
| Query style   | SQL over tables you define once                             | Purpose-built query language, interactive |
| Best for      | Deep history: months or years of CloudTrail, flow, ELB logs | Fast, recent, operational investigation   |
| Cost control  | Partitioning or partition projection by date and Region     | Log group retention settings              |
| Exam cue      | "every action by this key over six months"                  | "query the last hour of application logs" |

**Remember:** where the logs live decides the tool. Deep history in S3 means Athena; recent data in log groups means Logs Insights.

## Domain 2: Incident Response

### Deactivate Access Key vs Revoke Sessions vs Delete

|             | Deactivate access key             | Revoke sessions (`aws:TokenIssueTime` deny)                  | Delete key or role         |
| ----------- | --------------------------------- | ------------------------------------------------------------ | -------------------------- |
| Applies to  | Long-term IAM user keys           | Temporary STS credentials on a role                          | Either                     |
| Effect      | Authentication stops at once      | Every session issued before the cutoff loses all permissions | Permanent removal          |
| Reversible? | Yes                               | Yes, remove the inline policy                                | No                         |
| Evidence    | Key ID kept for CloudTrail pivots | Role and trust policy kept                                   | Lost                       |
| Phase       | Containment                       | Containment                                                  | Eradication, after scoping |
| Exam cue    | "leaked key in a public repo"     | "stop an in-progress session", "stolen instance credentials" | Rarely the first answer    |

**Remember:** keys can be switched off, but temporary credentials can only be denied. Deleting comes last.

### Security Group Isolation vs Network ACL Deny

|               | Isolation security group                      | Network ACL deny rule                                 |
| ------------- | --------------------------------------------- | ----------------------------------------------------- |
| Scope         | One instance's ENIs                           | Whole subnet                                          |
| Live sessions | Established tracked connections can persist   | Cut immediately (stateless, every packet checked)     |
| Side effects  | None on neighbors                             | Blocks every workload in the subnet matching the rule |
| Role in IR    | Standard per-instance containment             | Escalation to sever an attacker's active session      |
| Exam cue      | "isolate the instance without terminating it" | "terminate the attacker's existing connection now"    |

**Remember:** swap to the empty security group first, and add a NACL deny only when a live session has to die now.

### Tabletop Exercise vs Game Day vs Fault Injection Service

|               | Tabletop exercise                                 | Game day with sample findings                      | AWS Fault Injection Service                         |
| ------------- | ------------------------------------------------- | -------------------------------------------------- | --------------------------------------------------- |
| What runs     | People talking through the playbook               | The real pipeline, triggered by simulated findings | Real, controlled faults on real resources           |
| Tests         | Missing steps, ownership, contacts                | Detection-to-page wiring, access paths, tooling    | Detection firing and recovery restoring service     |
| Cost and risk | Lowest                                            | Moderate                                           | Highest, bounded by stop conditions                 |
| Exam cue      | "validate the plan with no infrastructure impact" | "verify findings reach on-call end to end"         | "inject failures to validate response and recovery" |

**Remember:** climb the ladder from talk to simulation to real faults, and end every rung with playbook updates.

### Amazon Detective vs Athena on CloudTrail

|          | Amazon Detective                                                                | Athena over the CloudTrail archive                        |
| -------- | ------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Model    | Prebuilt behavior graph of entities over time                                   | Ad hoc SQL over raw log files in S3                       |
| Setup    | Must be enabled before the incident to have history                             | Needs the archive and a table definition                  |
| Strength | Pivot from a finding to a role, instance, or IP history without writing queries | Precise timelines filtered by key ID, session name, or IP |
| Exam cue | "root cause", "blast radius", "investigate this finding"                        | "reconstruct every action by this key, in order"          |

**Remember:** Detective for fast pivots and scope, Athena for exact questions the graph cannot answer. Both depend on preparation.

## Domain 3: Infrastructure Security

### Security Groups vs Network ACLs vs Network Firewall

|                 | Security group                             | Network ACL                                   | AWS Network Firewall                                   |
| --------------- | ------------------------------------------ | --------------------------------------------- | ------------------------------------------------------ |
| Attaches to     | ENI                                        | Subnet                                        | Firewall endpoints that routing steers traffic through |
| State           | Stateful                                   | Stateless                                     | Stateless and stateful (Suricata-compatible) engines   |
| Rules           | Allow only, all evaluated                  | Allow and deny, first match by number         | 5-tuple, domain (SNI/Host), IPS signatures             |
| Unique strength | Reference other SGs as sources             | Explicit deny, subnet kill switch             | Egress domain allow lists, central inspection          |
| Exam cue        | "only the app tier may reach the database" | "deny a malicious CIDR", "cut a live session" | "block all egress except approved domains"             |

**Remember:** security groups express the flows you want, NACLs forbid what must never happen, and Network Firewall inspects what the other two cannot read.

### AWS WAF vs AWS Network Firewall

|               | AWS WAF                                             | AWS Network Firewall                                   |
| ------------- | --------------------------------------------------- | ------------------------------------------------------ |
| Layer         | L7 HTTP(S) only                                     | L3–L7, any protocol                                    |
| Placement     | CloudFront, ALB, API Gateway REST, AppSync          | Subnets inside the VPC, via routing                    |
| Direction     | Inbound web requests                                | Ingress, egress, and east-west                         |
| Typical rules | Managed OWASP groups, rate-based rules, Bot Control | Domain lists, Suricata IPS rules, 5-tuple filters      |
| Exam cue      | "SQL injection", "rate-limit logins", "scrapers"    | "inspect inter-VPC traffic", "filter outbound domains" |

**Remember:** WAF protects web entry points; Network Firewall polices the network. They layer rather than compete.

### Route 53 Resolver DNS Firewall vs Network Firewall Domain Filtering

|                 | DNS Firewall                                 | Network Firewall domain list                    |
| --------------- | -------------------------------------------- | ----------------------------------------------- |
| Acts on         | DNS queries to the VPC resolver              | Actual packets in the routed path               |
| Blocks          | The lookup (NXDOMAIN, override, or block)    | The connection, matched on SNI or Host          |
| Blind spot      | Direct-to-IP traffic and external resolvers  | Only traffic routed through its endpoints       |
| Cost and effort | Low, simple association to a VPC             | Higher, needs firewall subnets and routing      |
| Exam cue        | "stop instances resolving malicious domains" | "allow outbound HTTPS only to approved domains" |

**Remember:** DNS Firewall controls lookups, not packets. Pair it with Network Firewall, and allow outbound DNS only to the VPC resolver.

### Shield Standard vs Shield Advanced

|                 | Shield Standard                    | Shield Advanced                                                             |
| --------------- | ---------------------------------- | --------------------------------------------------------------------------- |
| Enrollment      | Automatic, free                    | Paid subscription with a one-year commitment; resources enrolled explicitly |
| Layers          | Common L3/4 attacks                | Enhanced L3/4 plus automatic L7 mitigation through a WAF web ACL            |
| Detection       | Baseline                           | Health-based via Route 53 health checks                                     |
| Support         | None                               | 24/7 Shield Response Team, optional proactive engagement                    |
| Cost protection | None                               | Credits for attack-driven scaling charges                                   |
| Exam cue        | "basic DDoS protection at no cost" | "reimburse scaling costs", "experts during an attack"                       |

**Remember:** anything about money, experts, or health-based detection means Advanced, and its L7 mitigation needs a web ACL.

### ECS Task Execution Role vs Task Role

|          | Task execution role                                               | Task role                           |
| -------- | ----------------------------------------------------------------- | ----------------------------------- |
| Used by  | ECS agent or Fargate                                              | Application code in the container   |
| Timing   | Task startup                                                      | Runtime                             |
| Grants   | Image pull, log writes, secrets injected from the task definition | The app's own AWS calls             |
| Failure  | Task never starts                                                 | AccessDenied inside a running task  |
| Exam cue | "unable to pull secrets or registry auth"                         | "the app cannot write to the table" |

**Remember:** a startup failure is the execution role (or a missing endpoint); a runtime denial is the task role.

## Domain 4: Identity and Access Management

### Identity Policies vs Permissions Boundaries vs SCPs vs RCPs

|                    | Identity-based policy      | Permissions boundary                        | Service control policy (SCP)                              | Resource control policy (RCP)                                     |
| ------------------ | -------------------------- | ------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| Attaches to        | User, group, or role       | One user or role                            | Organization root, OU, or member account                  | Organization root, OU, or member account                          |
| Grants access?     | Yes                        | No, ceiling only                            | No, ceiling only                                          | No, ceiling only                                                  |
| Constrains         | That identity              | That identity                               | Every principal in member accounts, including member root | Access to supported resources in member accounts, from any caller |
| Management account | Applies                    | Applies                                     | Not affected                                              | Not affected                                                      |
| Exam cue           | "grant the team access to" | "let teams create roles without escalating" | "no one in any member account may"                        | "no one outside the organization may reach our data"              |

**Remember:** only identity-based and resource-based policies say yes. Every ceiling must also include the action, and an explicit deny in any layer ends the evaluation.

### Same-Account Access vs Cross-Account Access

|                                                     | Same account                                                     | Cross account                                                |
| --------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------ |
| Grants needed                                       | Identity policy **or** resource policy                           | Identity policy **and** resource policy                      |
| Typical failure                                     | An explicit deny or a missing ceiling allow                      | Missing grant in the resource owner's policy                 |
| Resources without a resource policy (EC2, DynamoDB) | Identity policy alone                                            | Assume a role in the owning account                          |
| Exam cue                                            | "the bucket policy allows the role, but its IAM policy is empty" | "works in the dev account, fails from the analytics account" |

**Remember:** assuming a role in the owning account turns a cross-account problem back into a same-account evaluation.

### IAM Identity Center vs Direct SAML Federation to IAM

|                    | IAM Identity Center                                            | Direct SAML 2.0 to IAM                                      |
| ------------------ | -------------------------------------------------------------- | ----------------------------------------------------------- |
| Scale              | Built for many accounts in an organization                     | Configured account by account                               |
| Authorization unit | Permission set, provisioned as a role in each assigned account | Roles you create that trust the IAM SAML provider           |
| User lifecycle     | SCIM keeps users and groups in sync with the IdP               | Driven entirely by the assertion's role attribute           |
| STS call           | Handled for the user through the access portal                 | `AssumeRoleWithSAML`                                        |
| Exam cue           | "workforce access across all accounts, least overhead"         | "legacy setup", "single account", "broker calls STS itself" |

**Remember:** Identity Center is the default workforce answer. Direct SAML is right only when the stem signals a legacy or single-account constraint.

### Cognito User Pools vs Identity Pools

|                       | User pool                                  | Identity pool                                   |
| --------------------- | ------------------------------------------ | ----------------------------------------------- |
| Job                   | Authenticates app users                    | Exchanges a token for temporary AWS credentials |
| Output                | ID, access, and refresh tokens (JWTs)      | STS credentials mapped to IAM roles             |
| AWS access on its own | None                                       | Yes, through the mapped role                    |
| Guest users           | No                                         | Optional unauthenticated identities             |
| Exam cue              | "add sign-up, sign-in, and MFA to the app" | "mobile app writes directly to S3"              |

**Remember:** a user pool alone never reaches AWS resources. Keep the enhanced flow so Cognito picks the role, not the client.

### ABAC vs RBAC

|                   | Attribute-based (ABAC)                                              | Role-based (RBAC)                                                     |
| ----------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Decision based on | Matching tags, such as `aws:PrincipalTag` against `aws:ResourceTag` | The role or permission set assigned to a job function                 |
| Adding a project  | Tag people and resources; no policy change                          | New or edited roles and policies                                      |
| Main risk         | Anyone who can change tags can change their access                  | Role explosion as teams and environments multiply                     |
| Best fit          | Many teams by many environments with strong tag governance          | Structurally different jobs, services without tag-based authorization |
| Exam cue          | "scale without editing policies for each new project"               | "distinct job functions across accounts"                              |

**Remember:** ABAC is only as secure as the controls on who can tag. Real designs use RBAC for the shape of access and ABAC for its scope.

## Domain 5: Data Protection

### AWS KMS vs CloudHSM Custom Key Store vs External Key Store

|                       | Standard KMS key                             | Custom key store (CloudHSM)           | External key store (XKS)                       |
| --------------------- | -------------------------------------------- | ------------------------------------- | ---------------------------------------------- |
| Key material location | KMS-managed FIPS-validated HSMs              | Your single-tenant CloudHSM cluster   | Your HSM outside AWS, reached through a proxy  |
| Automatic rotation    | Yes (optional for customer managed keys)     | No                                    | No                                             |
| You operate           | Nothing                                      | Cluster availability, HA, and backups | Proxy and HSM uptime and latency on every call |
| Service integration   | Native                                       | Native, through KMS                   | Native, through KMS                            |
| Exam cue              | "auditable, centrally controlled encryption" | "sole-tenant HSM under our control"   | "key material must never reside in AWS"        |

**Remember:** each step up gives you more custody and more operational work. Pick the lowest level that meets the stated requirement.

### SSE-S3 vs SSE-KMS vs Client-Side Encryption

|                         | SSE-S3                          | SSE-KMS (customer managed key)                                        | Client-side encryption         |
| ----------------------- | ------------------------------- | --------------------------------------------------------------------- | ------------------------------ |
| Key controlled by       | S3                              | You, through the key policy                                           | You, outside S3                |
| Per-use audit           | No                              | Yes, in CloudTrail                                                    | Your own tooling               |
| Revoke access centrally | No                              | Yes, disable the key or edit its policy                               | Yes, it is your key            |
| Cost and limits         | Free                            | KMS request charges and quota (reduced by Bucket Keys)                | Your own compute               |
| Exam cue                | "encrypt at rest, nothing else" | "audit key use", "cross-account key control", "revoke access to data" | "AWS must never see plaintext" |

**Remember:** SSE-KMS throttling or cost points to S3 Bucket Keys. To enforce the method, deny uploads whose `s3:x-amz-server-side-encryption` header is wrong.

### Secrets Manager vs Parameter Store SecureString

|               | Secrets Manager                                                                     | Parameter Store SecureString                    |
| ------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------- |
| Rotation      | Built in (managed rotators for RDS, Redshift, DocumentDB; custom Lambda for others) | None built in                                   |
| Cross-account | Resource policy plus a customer managed key                                         | Only through advanced-tier sharing with AWS RAM |
| Multi-Region  | Native replicas, promotable                                                         | No native replication                           |
| Cost          | Per secret plus API calls                                                           | Standard tier free                              |
| Exam cue      | "must rotate automatically", "share with another account"                           | "encrypted config that changes only at deploy"  |

**Remember:** both need `kms:Decrypt` on the key when the value is read. A cross-account secret needs a customer managed key, because `aws/secretsmanager` cannot be shared.

### ALB TLS Termination vs NLB TCP Passthrough

|                              | ALB (HTTPS listener)                                      | NLB (TCP listener)                                |
| ---------------------------- | --------------------------------------------------------- | ------------------------------------------------- |
| TLS session                  | Terminated at the ALB, optionally re-encrypted to targets | One unbroken session from client to target        |
| Certificate location         | ACM certificate on the ALB                                | On the targets                                    |
| Target certificate validated | No                                                        | Not applicable; the client validates the target   |
| Layer 7 features             | Path routing, WAF, header changes                         | None                                              |
| Exam cue                     | "inspect with WAF and encrypt every hop"                  | "TLS must never be decrypted before the instance" |

**Remember:** an NLB with a TLS listener terminates just like an ALB. The listener type decides.

### Object Lock Governance Mode vs Compliance Mode

|                                        | Governance mode                                        | Compliance mode                                      |
| -------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------- |
| Can retention be shortened or removed? | Yes, by principals with `s3:BypassGovernanceRetention` | No one, including the root user                      |
| Prerequisite                           | Versioning                                             | Versioning                                           |
| Use it for                             | Protection with an admin override for mistakes         | Regulatory WORM retention                            |
| Exam cue                               | "protect, but allow authorized admins to override"     | "no one, including root, may delete before the date" |

**Remember:** a legal hold has no end date and stays until it is removed. Use it when the retention period is unknown.

## Domain 6: Security Foundations and Governance

### SCPs vs RCPs vs Declarative Policies

|                          | Service control policy                                 | Resource control policy                                          | Declarative policy                               |
| ------------------------ | ------------------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------ |
| Constrains               | What your principals in member accounts can do         | What any caller can do to your resources                         | A service's configuration in the account         |
| Stops outside attackers? | No, they are not your principals                       | Yes, for supported services                                      | Not its purpose                                  |
| Enforcement              | Request denied                                         | Request denied                                                   | Setting locked; member admins cannot change it   |
| Exam cue                 | "prevent any member account from disabling CloudTrail" | "no principal outside the org, even if a bucket policy is wrong" | "block public AMI and snapshot sharing org-wide" |

**Remember:** none of them grant access, and SCPs and RCPs do not apply to the management account. "Detect" or "report" points to AWS Config instead.

### AWS Organizations vs AWS Control Tower

|                 | AWS Organizations                                     | AWS Control Tower                                                             |
| --------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------- |
| What it is      | The multi-account service: OUs, billing, policy types | A managed landing zone built on top of Organizations                          |
| Sets up for you | Nothing beyond the organization                       | Security OU, log-archive and audit accounts, org logging, baseline controls   |
| Controls        | You write SCPs, RCPs, and other policies              | Preventive (SCPs), detective (Config rules), proactive (CloudFormation hooks) |
| New accounts    | Created bare                                          | Account Factory creates them already governed                                 |
| Exam cue        | "custom policy control, minimal managed tooling"      | "standardized, continuously governed landing zone, quickly"                   |

**Remember:** Control Tower is an opinionated operator of the same services, not a separate policy engine.

### CloudFormation StackSets vs AWS Service Catalog

|              | StackSets (service-managed)                                  | Service Catalog                                                   |
| ------------ | ------------------------------------------------------------ | ----------------------------------------------------------------- |
| Direction    | Pushed by a central admin                                    | Pulled by end users on demand                                     |
| Standardizes | A mandatory baseline in every target account                 | A menu of approved, hardened products                             |
| Permissions  | Execution roles created through Organizations trusted access | Launch role assumed through a launch constraint                   |
| New accounts | Automatic deployment when an account joins a targeted OU     | Portfolio shared across the organization                          |
| Exam cue     | "same security stack in every current and future account"    | "teams launch approved stacks without the underlying permissions" |

**Remember:** a baseline everyone must have means StackSets. A golden path teams choose from means Service Catalog.

### AWS Config vs AWS CloudTrail

|                  | AWS Config                                                   | AWS CloudTrail                                       |
| ---------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| Records          | Resource state (configuration items)                         | API events                                           |
| Answers          | "What did it look like, and was it compliant, on that date?" | "Who made which call, from where, and when?"         |
| Acts on findings | Rules plus SSM Automation remediation                        | Feeds detection and alerting; no compliance verdicts |
| Exam cue         | "was this security group compliant during the audit period?" | "who opened this security group?"                    |

**Remember:** the Config timeline links each state change to the CloudTrail events that caused it, and the exam expects you to use both.

### AWS Audit Manager vs AWS Artifact

|                            | Audit Manager                                                                                | AWS Artifact                                                   |
| -------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Evidence about             | Your own workloads                                                                           | AWS itself                                                     |
| Content                    | Config results, Security Hub findings, CloudTrail activity, API snapshots, filed per control | AWS SOC, PCI, and ISO reports, plus agreements such as the BAA |
| Shared responsibility side | Security in the cloud                                                                        | Security of the cloud                                          |
| Exam cue                   | "collect and organize evidence for our SOC 2 audit"                                          | "the auditor needs AWS's SOC 2 report"                         |

**Remember:** the exam pairs these two as distractors for each other. Ask whose compliance is being proven.

[← Back to the study guide](README.md)
