# SCS-C03 Glossary

204 SCS-C03 terms and services, each in one plain-English sentence.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w)

## A

- **ABAC**: Attribute-based access control, where access is granted by matching principal and resource tags instead of listing resources.
- **Account Factory**: The Control Tower feature that creates new accounts already enrolled, placed in an OU, and governed.
- **Advanced event selector**: A CloudTrail filter that limits which data events a trail records, for example to specific bucket ARNs.
- **AI services opt-out policy**: An Organizations policy that stops account content being used to improve AWS AI services.
- **Alternating-users rotation**: A database rotation strategy that swaps between two users so a valid credential always exists.
- **Amazon Detective**: An investigation service that builds a behavior graph from logs and findings to trace activity over time.
- **Amazon GuardDuty**: A managed threat detector that analyzes CloudTrail, VPC flow, and DNS activity for signs of compromise.
- **Amazon Inspector**: A continuous vulnerability scanner for EC2 instances, ECR images, and Lambda functions.
- **Amazon Macie**: A service that inspects S3 object contents to discover sensitive data such as PII and credentials.
- **Amazon Security Lake**: A security data lake in your account that collects logs across accounts and Regions and normalizes them to OCSF.
- **Amazon Verified Permissions**: A managed service for fine-grained authorization inside your own applications, using Cedar policies.
- **Anomaly detection band**: A CloudWatch model of a metric's expected range, learned from history, that an alarm can compare against.
- **Appliance mode**: A Transit Gateway attachment setting that keeps both directions of a flow in the same Availability Zone.
- **Approval step**: A pause in an automated runbook that waits for a human to approve a high-impact action.
- **ASFF**: The AWS Security Finding Format, the common JSON schema Security Hub uses for every finding.
- **AssumeRoleWithWebIdentity**: The STS API that trades an OIDC token, such as one from a CI pipeline, for temporary role credentials.
- **Audit account**: A Security OU account, also called the security-tooling account, that serves as delegated administrator for security services.
- **Auto-enable**: A delegated administrator setting that turns a service on automatically for every account that joins the organization.
- **Automated Forensics Orchestrator for Amazon EC2**: An AWS solution that automatically captures disk and memory from a flagged instance and stages it for analysis.
- **Automated sensitive data discovery**: A Macie mode that continuously samples all buckets and assigns each one a sensitivity score.
- **Automatic deployment**: A service-managed StackSets option that deploys to accounts when they join a targeted OU.
- **AutomationAssumeRole**: The IAM role an SSM Automation runbook runs under when it remediates a noncompliant resource.
- **AWS Artifact**: A self-service portal for AWS's own compliance reports and agreements.
- **AWS Audit Manager**: A service that collects evidence about your environment and files it against the controls of an audit framework.
- **AWS Certificate Manager (ACM)**: A service that issues and deploys TLS certificates to integrated services and renews the ones it issued.
- **AWS Control Tower**: A service that builds and governs a multi-account landing zone on top of Organizations.
- **AWS Fault Injection Service**: A service that runs controlled fault experiments, guarded by stop conditions, to test detection and recovery.
- **AWS Firewall Manager**: A service that centrally applies and maintains WAF, security group, Shield Advanced, and Network Firewall policies across accounts.
- **AWS Health event**: A notification AWS raises about your account, for example when it spots your access keys in a public place.
- **AWS managed key**: A KMS key named `aws/<service>` that appears in your account but has a fixed policy and cannot be used across accounts.
- **AWS owned key**: A KMS key held in AWS-internal accounts that you cannot see, audit, or manage.
- **AWS Private CA**: A managed private certificate authority for certificates trusted only by endpoints you control.
- **AWS Resilience Hub**: A service that assesses whether an application can meet its recovery time and recovery point objectives.
- **AWS Resource Access Manager (RAM)**: A service that shares live resources such as subnets and Transit Gateways with other accounts or OUs.
- **AWS Security Hub**: The service that aggregates findings from AWS and partner tools and scores accounts against security standards.
- **AWS STS**: The service that issues temporary credentials when a principal assumes a role, federates, or requests an MFA session.
- **AWS Verified Access**: A service that grants VPN-less access to internal applications after checking identity and device posture per request.
- **aws:MultiFactorAuthPresent**: A condition key that is set only on requests signed with temporary credentials and says whether MFA was used to get them.
- **aws:PrincipalOrgID**: A condition key that restricts access to principals belonging to a specific AWS Organization.
- **aws:ResourceOrgID**: A condition key that restricts access to resources owned by your AWS Organization.
- **aws:SecureTransport**: A condition key that is false for plain-HTTP requests, used in denies to require TLS.
- **aws:SourceArn**: A condition key that ties a service principal's access to a specific source resource, which stops the service-level confused deputy.
- **aws:TokenIssueTime**: A condition key holding when a session's credentials were issued, used to deny all older sessions.

## B

- **BoolIfExists**: A condition operator that also matches when the key is missing, which is why MFA-enforcing denies use it to catch access-key requests.
- **Bot Control**: A WAF managed rule group that classifies automated traffic so you can allow, block, or challenge it by category.
- **Break-glass access**: A tightly controlled, MFA-protected emergency path to elevated access that alerts on every use.
- **Break-glass procedure**: A documented emergency access path using sealed, MFA-protected credentials whose use is alarmed, audited, and followed by rotation.

## C

- **Centralized root access management**: An Organizations feature that removes member-account root credentials and allows short, task-scoped root sessions from a central account.
- **cfn-lint**: A linter that checks CloudFormation templates against the resource specification and best-practice rules.
- **Chain of custody**: The record of who collected, handled, and accessed each piece of evidence, and when.
- **Change set**: A preview of exactly what a stack update will add, modify, replace, or delete before it runs.
- **Classification job**: A scoped Macie scan of chosen buckets or prefixes that returns thorough findings for that scope.
- **CloudFormation Guard**: A policy-as-code tool whose rules check templates or resource configurations for compliance.
- **CloudFormation service role**: An IAM role that CloudFormation assumes to create resources, so deployers do not need those permissions.
- **CloudWatch Logs data protection policy**: A log group policy that audits and masks sensitive data, with unmasking gated by `logs:Unmask`.
- **Cognito identity pool**: A Cognito feature that exchanges user tokens for temporary AWS credentials mapped to IAM roles.
- **Cognito user pool**: A user directory that authenticates app users and issues ID, access, and refresh tokens but grants no AWS access.
- **Config aggregator**: A Config resource that collects compliance data from many accounts and Regions into one read-only view.
- **Configuration item**: A point-in-time record of a resource's configuration, created by the AWS Config recorder.
- **Conformance pack**: A deployable bundle of AWS Config rules and remediation actions that can be rolled out organization-wide.
- **Confused deputy**: A trusted service being tricked into acting for someone else, prevented with `aws:SourceArn` and `aws:SourceAccount` conditions.
- **Connection tracking**: Security group behavior that lets established, tracked flows continue even after the rule that allowed them is removed.
- **Containment**: Actions that stop an incident from spreading while keeping evidence intact.
- **Count action**: A non-terminating WAF action that records a match and lets evaluation continue.
- **Credential report**: A downloadable account-wide CSV showing the age and status of every IAM user's password, access keys, and MFA devices.
- **Cross-Region aggregation**: A Security Hub setting that replicates findings from linked Regions into one home Region.
- **Custom key store**: A KMS key store backed by your own CloudHSM cluster.
- **Customer managed key**: A KMS key you create and control, including its key policy, rotation, grants, deletion, and cross-account use.

## D

- **Data event**: A CloudTrail record of a high-volume data-plane operation, such as an S3 object read, that is off by default.
- **Declarative policy**: An Organizations policy that locks a service configuration so member-account admins cannot change it.
- **Delegated administrator**: A member account the management account authorizes to run a security service for the whole organization.
- **DeletionPolicy**: A CloudFormation resource attribute that retains or snapshots a resource when its stack is deleted.
- **DNS Firewall**: A Route 53 Resolver feature that blocks or allows domain lookups for a VPC.
- **DNS validation**: The ACM method of proving domain control with a CNAME record, which must stay in place for automatic renewal to work.
- **Drift detection**: A CloudFormation feature that compares deployed resources with their template and reports out-of-band changes.
- **DSSE-KMS**: S3 server-side encryption that applies two independent layers of encryption with KMS keys.
- **Dynamic reference**: A template placeholder that CloudFormation resolves from Secrets Manager or Parameter Store at deployment time.

## E

- **EC2 Image Builder**: A service that builds, tests, and distributes hardened AMIs and container images through pipelines.
- **ECR enhanced scanning**: Inspector-backed image scanning that runs on push and again when new vulnerabilities are published.
- **EKS Pod Identity**: An EKS feature that grants pods per-service-account IAM roles through an agent, without per-cluster OIDC setup.
- **ELB security policy**: The listener setting that fixes the minimum TLS version and cipher suites a load balancer will negotiate.
- **Encryption context**: Non-secret key-value pairs bound to a KMS operation that must match exactly to decrypt and are recorded in CloudTrail.
- **Endpoint policy**: A policy on a VPC endpoint that limits which principals and resources can be used through it.
- **Envelope encryption**: Encrypting data locally with a data key and storing that data key encrypted under a KMS key.
- **Eradication**: Removing the threat, such as malware, backdoor principals, or a compromised host, after evidence is captured.
- **External ID**: A vendor-assigned value required by a role's trust policy through `sts:ExternalId` to stop a third party being used as a confused deputy.
- **External key store (XKS)**: A KMS key store whose key material stays in an HSM outside AWS, reached through a proxy.

## F

- **ForAllValues**: A set operator that matches when every value matches, and also when the key is missing, so it is unsafe alone in an Allow.
- **Forensics account**: An isolated account that holds analysis tooling and copies of evidence, out of the attacker's reach.
- **FullAWSAccess**: The default AWS managed SCP that allows everything, kept in place by organizations that use a deny-list approach.

## G

- **Game day**: A hands-on rehearsal of the response plan against a realistic simulated incident.
- **Gateway endpoint**: A free route-table-based VPC endpoint for S3 and DynamoDB.
- **GetSessionToken**: The STS API that an IAM user calls with an MFA code to get an MFA-bearing session.
- **Glacier Vault Lock**: A feature that makes a Glacier vault's access policy immutable once it is locked.
- **Grant**: A programmatic, allow-only delegation on a KMS key, mostly used by AWS services acting for you.
- **GuardDuty sample findings**: Generated test findings that prove alerts travel all the way from detection to the responders.

## H

- **Hop limit**: The metadata token response setting that controls how many network hops the token can travel.

## I

- **IAM Access Analyzer**: A service that reports external and unused access, generates least-privilege policies from CloudTrail activity, and validates policies.
- **IAM policy simulator**: A tool that tests whether a principal would be allowed an action without making the real call.
- **IAM Roles Anywhere**: A service that lets workloads outside AWS exchange an X.509 certificate from a registered trust anchor for temporary role credentials.
- **IMDSv2**: The session-based version of the instance metadata service that requires a token obtained through a PUT request.
- **Implicit deny**: The default outcome for any request that no policy explicitly allows.
- **Imported certificate**: A third-party certificate loaded into ACM that ACM never renews.
- **Imported key material (BYOK)**: Key material you generate and import into KMS, with an optional expiry and no automatic rotation.
- **Incident response lifecycle**: The NIST-aligned cycle of preparing, detecting and analyzing, containing and recovering, then reviewing afterward.
- **Incident response role**: A pre-provisioned, scoped IAM role in each account that responders assume cross-account.
- **Inspector score**: A contextual severity that adjusts CVSS for factors such as network reachability and exploit availability.
- **Interface endpoint**: A PrivateLink ENI in your subnet that provides private access to an AWS or partner service.
- **IRSA**: IAM Roles for Service Accounts, which links a Kubernetes service account to an IAM role using the cluster's OIDC identity provider.
- **Isolation security group**: A security group with no inbound or outbound rules used to cut a compromised instance off from the network.

## K

- **Key policy**: The resource policy on a KMS key that is the root of trust, and without which IAM policies have no effect on the key.

## L

- **Landing zone**: A secure multi-account environment with identity, logging, and guardrails set up before any workload arrives.
- **LatestDeliveryError**: The CloudTrail trail status field that reports why log delivery to S3 is failing.
- **Launch constraint**: A Service Catalog setting that provisions a product under a launch role instead of the user's own permissions.
- **Log archive account**: A dedicated account that receives the organization's logs so a compromised workload account cannot erase them.
- **Log file integrity validation**: A CloudTrail feature that delivers signed, chained hash digests so you can prove log files were not altered.
- **Log-archive account**: A Security OU account that holds organization-wide logs in storage that workload teams cannot change.

## M

- **MACsec**: Layer 2 encryption available on supported Direct Connect connections.
- **Managed data identifier**: A built-in Macie detector for a common sensitive data type such as credentials or financial data.
- **Managed rule group**: A versioned set of WAF rules maintained by AWS or a Marketplace vendor.
- **Management account**: The account that owns the organization and billing, which SCPs and RCPs never restrict.
- **Management event**: A CloudTrail record of a control-plane API call, logged by default.
- **Metric filter**: A CloudWatch Logs pattern that turns matching log events into a metric you can alarm on.
- **Multi-Region key**: A set of related KMS keys in different Regions that share key ID and material, so ciphertext decrypts in any of them.
- **Mutual TLS (mTLS)**: A TLS handshake in which the client also presents a certificate, so the server authenticates the client.

## N

- **Network Access Analyzer**: A tool that finds network paths that break your stated access intent.
- **NODATA / SKIPDATA**: Flow log record statuses meaning no traffic in the interval, or records lost to an error or capacity limit.
- **NoEcho**: A parameter attribute that masks a value in console and API output but encrypts nothing.

## O

- **Object Lock compliance mode**: An S3 retention mode in which no one, including root, can delete or overwrite an object until retention ends.
- **OCSF**: The Open Cybersecurity Schema Framework, an open schema for security events that Security Lake stores as Parquet.
- **OpsCenter**: A Systems Manager feature that tracks operational and security issues as OpsItems with related runbooks attached.
- **Order of volatility**: Capturing the most short-lived evidence, such as memory, before it is lost, and never shutting down before capture.
- **Organization trail**: A CloudTrail trail that logs every current and future member account and cannot be changed by members.
- **Organizational unit (OU)**: A group of accounts in an organization where policies attach and are inherited.
- **Origin access control (OAC)**: The CloudFront mechanism that signs requests to an S3 origin so the bucket can admit only your distribution.
- **Origin protocol policy**: The CloudFront setting that controls whether the edge connects to the origin over HTTPS.
- **Origin-facing prefix list**: The AWS-managed prefix list of CloudFront addresses used to restrict an origin's security group.

## P

- **Patch baseline**: A Patch Manager definition of which patches are approved for a set of instances.
- **Pending deletion**: The 7-to-30-day waiting state of a KMS key scheduled for deletion, during which it can still be recovered.
- **Permission set**: An IAM Identity Center template that is provisioned as an IAM role in each account where it is assigned.
- **Permissions boundary**: A managed policy on a user or role that caps its maximum permissions and grants nothing on its own.
- **Persistence**: Footholds an attacker adds, such as new users, keys, roles, or trust-policy changes, to survive credential rotation.
- **Phishing-resistant MFA**: An authenticator, such as a FIDO2 security key or passkey, whose credential is bound to the real sign-in origin so a lookalike page cannot replay it.
- **Preparation**: The phase in which responder access, tooling, contacts, and logging are put in place before any incident.
- **Proactive control**: A Control Tower control, implemented as a CloudFormation hook, that checks resources before they are provisioned.
- **Protection plan**: An optional GuardDuty feature, such as S3 Protection or Runtime Monitoring, that extends detection to another data source and is enabled separately.

## R

- **Rate-based rule**: A WAF rule that acts on aggregation keys, such as source IPs, whose request rate exceeds a threshold.
- **Reachability Analyzer**: A tool that analyzes configuration to show whether a path exists between two endpoints and what blocks it.
- **Recovery**: Restoring service from known-good sources such as clean AMIs, backups, and rotated secrets.
- **Resolver query logging**: A Route 53 feature that records the DNS queries VPC resources make and the answers they receive.
- **Resource control policy (RCP)**: An Organizations policy that caps what any caller can do to supported resources in member accounts.
- **Resource perimeter**: A set of controls, usually an RCP on `aws:PrincipalOrgID`, that keeps organization resources unreachable from outside.
- **Resource-based policy**: A policy on a resource, such as a bucket, key, or queue, that can grant access to principals, including those in other accounts.
- **Revoke active sessions**: The IAM console action that attaches a deny policy for every role session issued before the current time.
- **Role chaining**: Using credentials from one assumed role to assume another, which caps the session at one hour.
- **Root cause analysis**: Tracing the full causal chain of an incident so controls can be changed to prevent a repeat.
- **Rotation staging labels**: The Secrets Manager version labels `AWSPENDING`, `AWSCURRENT`, and `AWSPREVIOUS` that track rotation progress.
- **Rule action override**: Changing the action of a single rule inside a managed group, usually to Count, without dropping the group.

## S

- **S3 Block Public Access**: Account- or bucket-level settings that override public grants from bucket policies and ACLs.
- **S3 Bucket Key**: A bucket-level key from KMS that S3 uses to derive object keys, cutting KMS requests under SSE-KMS.
- **S3 Object Lock**: WORM protection for versioned S3 objects in governance or compliance mode, plus legal holds.
- **S3 presigned URL**: A URL signed with the creator's credentials that lets its holder act as the signer for one request until it expires.
- **S3 server access logs**: Best-effort request logs for a bucket that include anonymous requests.
- **SCIM**: A provisioning protocol that keeps IAM Identity Center users and groups in sync with an external identity provider.
- **Scope-down statement**: A condition that limits which requests a rate-based rule or managed group evaluates.
- **Secret replica**: A read-only copy of a Secrets Manager secret in another Region that stays in sync until it is promoted.
- **Security alternate contact**: The account contact AWS uses to reach your security team about abuse and exposed credentials.
- **Security Hub custom action**: An analyst-triggered action on selected findings that emits an EventBridge event to a responder.
- **Security score**: The percentage of enabled controls in a Security Hub standard that currently pass.
- **Service control policy (SCP)**: An Organizations policy that caps the permissions of principals in member accounts without granting any.
- **Session Manager**: A Systems Manager feature that gives audited shell access without inbound ports or SSH keys.
- **Session policy**: A policy passed when a session is created that can only narrow the role's permissions for that session.
- **Session tag**: A tag attached to a role session that policies read through `aws:PrincipalTag`, optionally carried through role chaining.
- **Shield Response Team**: The AWS team that Shield Advanced customers can engage around the clock during a DDoS event.
- **Signed cookie**: A CloudFront credential that grants time-limited access to many private objects without changing their URLs.
- **SNS message data protection**: Topic policies that audit, de-identify, or block messages containing sensitive data.
- **Stack policy**: A CloudFormation document that controls which stack resources can be changed during updates.
- **StackSets**: A CloudFormation feature that pushes a single template to many accounts and Regions from one administration point.
- **State Manager association**: A Systems Manager setting that applies a document to instances on a schedule and reapplies it when state drifts.
- **Stateful rule group**: A Network Firewall rule set, compatible with Suricata, that tracks connections and can match domains by SNI or Host.
- **sts:DecodeAuthorizationMessage**: An STS action that decodes the encoded authorization failure some services return with an AccessDenied error.
- **Subordinate CA**: An issuing certificate authority signed by the root CA, used so a compromised issuer can be replaced without rebuilding root trust.
- **Subscriber**: A consumer of Security Lake data, either notified of new objects (data access) or querying tables in place (query access).
- **Subscription filter**: A CloudWatch Logs rule that streams matching events to Kinesis, Firehose, or Lambda.
- **Suppression rule**: A GuardDuty filter that sends matching findings straight to the archive so they never reach downstream consumers.
- **Suspended OU**: A quarantine OU whose restrictive SCP applies a near-total deny to any account moved into it.
- **Systems Manager Automation document**: A versioned, executable runbook that performs response steps with scoped permissions and full logging.

## T

- **Tabletop exercise**: A discussion-based walk-through of a scenario against the written playbook.
- **Tag immutability**: An ECR setting that stops an existing image tag from being pointed at a different image.
- **Tag policy**: An Organizations policy that standardizes tag keys and values and reports or blocks noncompliant tagging.
- **Task execution role**: The IAM role ECS uses at task startup to pull images, write logs, and inject secrets.
- **Task role**: The IAM role the application inside an ECS task uses for its own AWS API calls.
- **terminatingRuleId**: The WAF log field identifying which rule ended evaluation with Allow or Block.
- **Termination protection**: An EC2 setting that blocks terminate API calls, though Auto Scaling can still terminate the instance.
- **TLS passthrough**: Forwarding encrypted traffic unchanged to the target, as an NLB TCP listener does, so there is one unbroken session.
- **Tokenization**: Replacing a sensitive value with a token and keeping the real value in a separate protected store.
- **Trust policy**: The resource-based policy on a role that defines which principals may assume it and under which conditions.
- **Trusted access**: The Organizations setting that lets a service operate across every account in the organization.
- **Trusted IP list**: A GuardDuty list of addresses for which findings are not generated at all.
- **Truststore**: The PEM bundle of trusted CA certificates that API Gateway checks client certificates against for mutual TLS.

## V

- **Viewer protocol policy**: The CloudFront setting that controls whether clients must use HTTPS to reach the edge.

## W

- **WCU**: A web ACL capacity unit, the complexity cost each WAF rule consumes against the web ACL's limit.
- **Web ACL**: An AWS WAF resource holding prioritized rules and a default action, associated with a supported resource.
- **Web ACL scope**: Whether a web ACL is global for CloudFront (created in us-east-1) or regional for ALB, API Gateway, and AppSync.

[← Back to the study guide](README.md)
