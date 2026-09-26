# SCS-C03 Sample Questions with Answers

20 worked practice questions for the **AWS Certified Security – Specialty (SCS-C03)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SCS-C03 practice questions](https://www.savemycert.com/practice/aws-security-specialty/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide) on SaveMyCert.

## Question 1

*Detection*

**A company runs 50 AWS accounts under AWS Organizations with workloads deployed in three Regions. The security team, which operates from a dedicated security tooling account, needs a single view of all security findings from every account and every Region, with the ability to manage finding workflow states centrally. Which design meets these requirements?** Choose one.

- **a.** Designate the security tooling account as the AWS Security Hub delegated administrator, enable Security Hub across all member accounts, and configure cross-Region aggregation into one home Region.
- **b.** Enable Amazon Security Lake with the security tooling account as delegated administrator and have analysts triage findings from the OCSF tables in Amazon Athena.
- **c.** Enable AWS Security Hub in the Organizations management account and configure each member account to forward findings to it with per-account EventBridge rules.
- **d.** Enable Amazon GuardDuty in every account and Region, and have analysts review each account's GuardDuty console during shift handovers.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Delegated administration gives the security tooling account organization-wide visibility and management of findings, and cross-Region aggregation continuously replicates findings from linked Regions into a single home Region — one pane of glass across all 50 accounts and 3 Regions.
- **b** ❌ Security Lake stores and normalizes security data for analytics and retention; it does not provide a finding triage console or manage workflow states — that is Security Hub's role.
- **c** ❌ Running security operations in the management account violates best practice, and hand-built per-account EventBridge forwarding recreates what delegated administration with cross-Region aggregation already provides natively.
- **d** ❌ GuardDuty is a finding producer, not an aggregator, and reviewing 150 account-Region consoles by hand is exactly the manual sprawl centralized aggregation is designed to eliminate.

**The concept.** AWS Security Hub delivers organization-wide finding visibility through two mechanisms: delegated administration (a member account manages findings for every account) and cross-Region aggregation (findings from linked Regions replicate continuously into one home Region).

**Why this is correct.** Designating the security tooling account as the Security Hub delegated administrator and enabling cross-Region aggregation is the native pattern for a single view of findings across many accounts and Regions, including bidirectional workflow-state updates. GuardDuty alone produces findings but aggregates nothing across the estate. Security Lake normalizes and stores data for analytics but has no triage or workflow capability. Administering Security Hub from the management account keeps daily security operations in the most privileged account and adds fragile hand-built forwarding that the service already provides.

**How to reason it out**

1. From the Organizations management account, designate the security tooling account as the Security Hub delegated administrator.
2. Use central configuration from the delegated administrator to enable Security Hub across all member accounts.
3. Choose one aggregation (home) Region and link the other two Regions so findings replicate into it.
4. Triage and manage finding workflow states from the delegated administrator in the home Region.

> **Exam tip:** A single view of findings across accounts and Regions is Security Hub with a delegated administrator plus cross-Region aggregation — never manual console reviews or the management account.

</details>

📖 Learn this topic: [Designing Security Monitoring and Alerting Across an AWS Organization](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-alerting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 2

*Detection*

**A security team has configured AWS Security Hub with cross-Region aggregation: us-east-1 is the home Region, with eu-west-1 and ap-southeast-2 linked. They now need Amazon EventBridge rules that page the on-call engineer for critical findings and open tickets for the rest, covering findings that originate in any of the three Regions. Where must the EventBridge rules be created to achieve this with the LEAST duplication?** Choose one.

- **a.** In the Organizations management account's default Region, because organization-wide events are always routed to the management account.
- **b.** Only in eu-west-1 and ap-southeast-2, because the home Region deduplicates events and suppresses local rule matches.
- **c.** Only in us-east-1, because findings replicated from linked Regions raise EventBridge events in the aggregation Region.
- **d.** In all three Regions, because EventBridge events are only emitted in the Region where a finding was originally generated.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Security Hub events are raised in the accounts and Regions where Security Hub processes findings; nothing routes them automatically to the management account, and security automation should not live there anyway.
- **b** ❌ The home Region is precisely where the consolidated event stream exists; it does not suppress rule matches, and building rules only in linked Regions would miss findings generated in us-east-1 itself.
- **c** ✅ Cross-Region aggregation continuously replicates findings into the home Region, and the replicated findings raise EventBridge events there — so one set of rules in us-east-1 covers findings from all three Regions.
- **d** ❌ This ignores the defining benefit of aggregation: replicated findings raise events in the home Region, so per-Region rule duplication is unnecessary.

**The concept.** Security Hub cross-Region aggregation replicates findings — including updates — from linked Regions into the home Region, and those replicated findings raise EventBridge events in the home Region.

**Why this is correct.** Because replicated findings raise events in the aggregation Region, alerting rules, ticketing integrations, and dashboards need to exist only in us-east-1; a single High/Critical paging rule and a catch-all ticketing rule there cover the whole estate. Duplicating rules in every Region wastes effort and drifts over time. Routing through the management account misstates how Security Hub emits events and violates the delegated-administration pattern. Building rules only in the linked Regions would miss home-Region findings and forfeits the consolidation aggregation provides.

**How to reason it out**

1. Confirm cross-Region aggregation is enabled with us-east-1 as the home Region and the other Regions linked.
2. In us-east-1, create an EventBridge rule matching Security Hub findings with High and Critical severity, targeting the paging SNS topic.
3. Create a second rule in us-east-1 matching remaining findings, targeting the ticketing queue.
4. Verify a test finding generated in a linked Region triggers the rules in us-east-1.

> **Exam tip:** With cross-Region aggregation, build EventBridge alerting once in the home Region — replicated findings raise their events there.

</details>

📖 Learn this topic: [Designing Security Monitoring and Alerting Across an AWS Organization](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-alerting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 3

*Detection*

**A company with 40 AWS accounts under AWS Organizations must capture control-plane API activity from every existing account and every account created in the future, delivered to one central S3 bucket, with no per-account configuration and no ability for individual account administrators to opt out. Which CloudTrail design meets all of these requirements?** Choose one.

- **a.** Create a multi-Region trail in each of the 40 accounts with CloudFormation StackSets, all delivering to the central bucket.
- **b.** Create a multi-Region organization trail from the management account (or a CloudTrail delegated administrator), delivering to a bucket in the dedicated log archive account.
- **c.** Rely on the 90-day CloudTrail event history available in every account and query it centrally when investigations require it.
- **d.** Enable Amazon Security Lake with CloudTrail as a source, which replaces the need for any trail configuration.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Per-account trails require redeployment for new accounts, drift over time, and remain stoppable by each account's own administrators — failing both the future-account and opt-out requirements.
- **b** ✅ An organization trail is created once, automatically covers every existing and future member account, delivers centrally, and cannot be modified, stopped, or deleted by member account administrators.
- **c** ❌ Event history is per-account, limited to 90 days of management events, and never delivered to S3 — it satisfies none of the centralization, retention, or tamper-resistance requirements.
- **d** ❌ Security Lake collects and normalizes CloudTrail data for analytics, but the requirement is a central raw CloudTrail archive under the organization's control; Security Lake is a complement, not the trail construct itself.

**The concept.** An organization trail — created from the Organizations management account or a CloudTrail delegated administrator — automatically logs every existing and future member account to one central bucket, and member accounts cannot modify, stop, or delete it.

**Why this is correct.** The four requirements (all accounts, future accounts, central delivery, no member opt-out) are the four defining properties of an organization trail. StackSets-deployed per-account trails miss new accounts until redeployed and stay under member-admin control. Security Lake is a normalization and analytics layer, not the mechanism that establishes organization-wide trail logging. The 90-day event history is a per-account console convenience, not an archive.

**How to reason it out**

1. From the management account or CloudTrail delegated administrator, create an organization trail.
2. Make it multi-Region so activity in unused Regions is captured.
3. Point delivery at the hardened bucket in the log archive account.
4. Verify a new test account's activity appears in the central bucket with no additional setup.

> **Exam tip:** One organization trail covers every current and future account centrally, and member administrators cannot stop or modify it.

</details>

📖 Learn this topic: [Designing Security Logging Solutions: CloudTrail, Flow Logs, Central Archives](https://www.savemycert.com/revision/aws-security-specialty/aws-security-logging-solutions/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 4

*Incident Response*

**A security architect is documenting an incident response plan aligned with the AWS Security Incident Response Guide. During which phase should the team create scoped responder IAM roles, stand up a dedicated forensics account, and register security contacts on every account?** Choose one.

- **a.** Preparation
- **b.** Containment, eradication, and recovery
- **c.** Post-incident activity
- **d.** Detection and analysis

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Provisioning responder access, staging a forensics account, and registering contacts are all preparation activities — they must be in place before any event so responders are not building access mid-incident.
- **b** ❌ This phase executes the response using pre-staged roles and accounts. Creating IAM permissions or a forensics account here is slow and, if IAM itself is compromised, potentially dangerous.
- **c** ❌ Post-incident work is root-cause analysis and control iteration after the event; the forensics account and responder roles were needed long before this point.
- **d** ❌ This phase validates the signal and reconstructs who did what; it consumes the access and tooling prepared earlier rather than building it.

**The concept.** The AWS Security Incident Response Guide follows four phases: preparation; detection and analysis; containment, eradication, and recovery; and post-incident activity. Preparation is the phase Task 2.1 tests hardest.

**Why this is correct.** Scoped responder roles, a dedicated forensics account, and registered contacts are all controls that must exist before an incident, which is the definition of the preparation phase. Detection and analysis, containment, and post-incident activity all consume what preparation staged; trying to create responder access during them is the anti-pattern the guide warns against.

**How to reason it out**

1. Recognize the four AWS IR phases and their goals.
2. Classify each listed task: responder roles, forensics account, contacts are all access/tooling staged in advance.
3. Map staging-in-advance to the preparation phase.
4. Reject the operational phases, which use rather than build these controls.

> **Exam tip:** Anything that must already exist when the alarm fires — responder roles, forensics account, contacts, runbooks — belongs to preparation, the most heavily tested IR phase.

</details>

📖 Learn this topic: [Design and Test an AWS Incident Response Plan (SCS-C03)](https://www.savemycert.com/revision/aws-security-specialty/aws-incident-response-plan/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 5

*Incident Response*

**A company with 40 AWS accounts under AWS Organizations wants responders to be able to investigate and contain incidents in any account within minutes, without an administrator hand-crafting IAM permissions while an incident is in progress. Which design BEST meets this requirement?** Choose one.

- **a.** Rely on AWS Support to grant the security team temporary access to affected accounts when they open a case.
- **b.** Give the incident response team AdministratorAccess in the management account and have them create IAM users in affected accounts when an incident occurs.
- **c.** Pre-provision a dedicated incident response role in every account, scoped to investigation reads plus targeted containment actions, that responders assume cross-account from the security account.
- **d.** Store long-term access keys for a break-glass admin user in each account inside a shared password vault for responders to use during incidents.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ AWS will not investigate inside your workloads for you under the shared responsibility model, and waiting on a support case defeats the minutes-not-hours requirement.
- **b** ❌ Creating access mid-incident is slow and error-prone, standing IAM users are a liability, and if the incident is an IAM compromise this path may be unavailable or actively dangerous.
- **c** ✅ Responder access exists before the event, is scoped to what responders actually need, and the cross-account assumption is logged in CloudTrail — exactly the prepared, auditable access the guide recommends.
- **d** ❌ Long-term keys distributed broadly are a large attack surface, and this is not scoped responder access — break-glass is a tightly controlled last resort, not the primary responder path.

**The concept.** The most tested preparation idea is that responder access must be pre-provisioned. A scoped IR role in every account, assumed cross-account from a central security account, is the standard pattern.

**Why this is correct.** The pre-provisioned scoped IR role gives immediate, least-privilege, auditable access from one identity boundary. Building IAM users mid-incident is slow and fails when IAM is the thing compromised. Distributed long-term break-glass keys are an unscoped attack surface, not the everyday responder path. AWS Support does not perform in-account investigation for you.

**How to reason it out**

1. Design a least-privilege IR role: broad read plus targeted containment (modify security groups, deactivate keys, snapshot volumes, tag).
2. Deploy the role to every account with a trust policy allowing assumption from the security account.
3. Rehearse the cross-account assumption so responders are practiced.
4. Rely on CloudTrail to record every responder assume-role and action.

> **Exam tip:** Cross-account, pre-provisioned, least-privilege responder roles beat any plan that creates access during the incident.

</details>

📖 Learn this topic: [Design and Test an AWS Incident Response Plan (SCS-C03)](https://www.savemycert.com/revision/aws-security-specialty/aws-incident-response-plan/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 6

*Incident Response*

**At 2 a.m. GuardDuty reports Backdoor:EC2/C&CActivity.B on a production EC2 instance backed by an EBS volume. The team must preserve evidence for a possible prosecution. Which action should the responder take FIRST?** Choose one.

- **a.** Stop the instance so it can be examined offline later.
- **b.** Reboot the instance to clear the malicious processes.
- **c.** Terminate the instance immediately to stop the command-and-control activity.
- **d.** Create EBS snapshots of the instance's volumes before making any change to the instance.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Stopping the instance loses volatile memory and, on instance-store-backed instances, the ephemeral disks; evidence capture must precede any stop.
- **b** ❌ A reboot destroys volatile memory and disrupts the disk state, contaminating evidence while not reliably removing a persistent backdoor.
- **c** ❌ Terminating first destroys memory, the instance store, and possibly the EBS volumes if delete-on-termination is set — exactly the evidence a prosecution needs.
- **d** ✅ Snapshotting first captures the disk exactly as the attacker left it, giving a defensible point-in-time baseline; every later action alters state, so evidence must be preserved before anything else.

**The concept.** Order of operations is everything in live response: capture evidence before any destructive or state-altering action. The EBS snapshot is the defensible baseline.

**Why this is correct.** Snapshotting the volumes first preserves the disk exactly as found. Terminating, stopping, or rebooting all destroy volatile or on-disk evidence before it is captured, which is fatal when evidence must support prosecution.

**How to reason it out**

1. Validate the finding and identify the affected volumes.
2. Create EBS snapshots of every attached volume first.
3. Then proceed to isolate, capture memory, and eradicate.
4. Never terminate or stop before snapshots exist.

> **Exam tip:** Snapshot EBS volumes before anything else on a compromised instance — terminating, stopping, or rebooting first destroys the evidence.

</details>

📖 Learn this topic: [Responding to AWS Security Events: Compromised EC2, Credentials, and S3](https://www.savemycert.com/revision/aws-security-specialty/aws-security-incident-response/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 7

*Infrastructure Security*

**A company runs a public API behind an internet-facing Network Load Balancer (NLB) that forwards TCP traffic to EC2 instances. After an OWASP Top 10 assessment, the security team wants to inspect and filter inbound HTTP requests with AWS WAF managed rules. What is the correct way to make WAF protection possible for this workload?** Choose one.

- **a.** Enable AWS Shield Advanced on the NLB, which applies the OWASP managed WAF rules automatically.
- **b.** Attach an AWS WAF web ACL to each EC2 instance's elastic network interface using an instance-level association.
- **c.** Place an Amazon CloudFront distribution in front of the NLB and associate a CloudFront-scoped AWS WAF web ACL with the distribution.
- **d.** Associate an AWS WAF web ACL directly with the Network Load Balancer and enable the Core rule set.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Shield Advanced provides DDoS protection and can auto-mitigate layer 7 attacks only where a WAF web ACL is already associated; it does not add WAF to an NLB or apply OWASP content rules on its own.
- **b** ❌ WAF has no per-ENI or per-EC2-instance association; it only attaches to CloudFront, ALB, API Gateway REST stages, AppSync, Cognito user pools, and App Runner, so this is not a valid deployment.
- **c** ✅ WAF attaches to CloudFront, so introducing a CloudFront distribution as the public entry point creates a supported layer 7 insertion point where the web ACL can inspect and filter HTTP requests before they reach the NLB origin.
- **d** ❌ AWS WAF cannot be associated with a Network Load Balancer at all — NLBs operate at layer 4 and are not a supported WAF attachment point, so this configuration is impossible.

**The concept.** AWS WAF only associates with CloudFront distributions, Application Load Balancers, API Gateway REST API stages, AppSync GraphQL APIs, Cognito user pools, and App Runner services — never with EC2 instances or Network Load Balancers.

**Why this is correct.** Because an NLB is not a WAF attachment point, the workload needs a supported layer 7 entry point, and putting CloudFront in front of the NLB provides exactly that so a CloudFront-scoped web ACL can filter HTTP requests. Associating WAF directly with the NLB is impossible. There is no per-EC2 or per-ENI WAF association. Shield Advanced defends against DDoS and can auto-mitigate L7 floods only when a web ACL already exists; it does not add WAF coverage or OWASP content filtering to an NLB by itself.

**How to reason it out**

1. Recognize that the NLB and EC2 instances are not valid WAF attachment points.
2. Introduce a supported insertion point by placing CloudFront in front of the workload.
3. Create a web ACL in the CloudFront (global) scope in us-east-1 and add AWS Managed Rules such as the Core rule set.
4. Associate the web ACL with the distribution and lock the origin so traffic must pass through CloudFront.

> **Exam tip:** To use AWS WAF with an NLB or bare EC2, you must add a supported layer 7 insertion point such as CloudFront — WAF never attaches to an NLB or an instance directly.

</details>

📖 Learn this topic: [Edge Security on AWS: WAF, Shield, and CloudFront as Controls](https://www.savemycert.com/revision/aws-security-specialty/aws-edge-security-waf-shield-cloudfront/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 8

*Infrastructure Security*

**An e-commerce platform served through Amazon CloudFront experienced a large volumetric DDoS attack. Auto Scaling and data transfer charges spiked during the event, and the finance team is disputing the resulting bill. The security team wants AWS to absorb scaling charges directly attributable to future DDoS attacks and to have expert help available during an active event. Which solution meets these requirements?** Choose one.

- **a.** Rely on AWS Shield Standard, which is automatically enabled and reimburses DDoS-related scaling charges for all customers.
- **b.** Subscribe to AWS Shield Advanced and enroll the CloudFront distribution and related resources, using its DDoS cost protection and Shield Response Team access.
- **c.** Enable AWS Firewall Manager, which reimburses DDoS scaling costs across the organization.
- **d.** Add a rate-based AWS WAF rule and request AWS Support credits through a standard support case after each attack.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Shield Standard is free and provides automatic L3/4 mitigation, but it offers no cost protection and no access to the Shield Response Team, so it cannot refund scaling charges or provide event support.
- **b** ✅ Shield Advanced provides DDoS cost protection credits for scaling charges caused by attacks on protected resources and 24/7 access to the Shield Response Team, directly meeting both the billing and expert-support requirements.
- **c** ❌ Firewall Manager centrally deploys and enforces WAF and Shield Advanced policies across accounts, but it is a management layer and does not itself provide cost protection or attack-time support.
- **d** ❌ A rate-based rule helps mitigate L7 floods but provides no billing protection, and ad hoc support credits are not a guaranteed, contractual DDoS cost-protection mechanism the way Shield Advanced credits are.

**The concept.** AWS Shield Advanced adds DDoS cost protection (credits for scaling charges caused by an attack on protected resources) and 24/7 Shield Response Team access on top of the always-on L3/4 mitigation that Shield Standard provides for free.

**Why this is correct.** The two requirements — absorb attack-driven scaling charges and provide expert help during events — map precisely to Shield Advanced cost protection and SRT access, which is why enrolling the distribution in Shield Advanced is correct. Shield Standard has neither capability. A rate-based WAF rule mitigates traffic but gives no billing relief or contractual support. Firewall Manager deploys Shield/WAF policies at scale but does not itself reimburse costs or staff an event.

**How to reason it out**

1. Identify that the requirement includes both cost protection and attack-time expert support.
2. Subscribe to AWS Shield Advanced (one-year commitment).
3. Explicitly enroll the CloudFront distribution and any related protected resources.
4. Engage the Shield Response Team during events and claim cost-protection credits for attack-driven scaling charges.

> **Exam tip:** Reimbursement of DDoS-driven scaling charges plus expert help during an attack is the signature of Shield Advanced (cost protection + SRT) — Shield Standard offers neither.

</details>

📖 Learn this topic: [Edge Security on AWS: WAF, Shield, and CloudFront as Controls](https://www.savemycert.com/revision/aws-security-specialty/aws-edge-security-waf-shield-cloudfront/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 9

*Infrastructure Security*

**A web application running on EC2 has a server-side request forgery (SSRF) vulnerability. An attacker used it to make the application fetch http://169.254.169.254/latest/meta-data/iam/security-credentials/ and exfiltrated the instance role's temporary credentials. Which change would MOST directly prevent this specific credential-theft technique on the affected fleet?** Choose one.

- **a.** Enable AWS WAF on the instances to block requests to the metadata endpoint.
- **b.** Enforce IMDSv2 by setting HttpTokens to required so metadata reads require a token obtained via a custom-header PUT request.
- **c.** Add a security group rule denying outbound traffic to 169.254.169.254.
- **d.** Attach static IAM access keys to the instances instead of using an instance role.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ WAF does not attach to EC2 instances and inspects inbound web requests at edge services, not an application's outbound fetches to the internal metadata service, so it cannot stop this SSRF.
- **b** ✅ IMDSv2 requires a session token retrieved with a PUT request carrying a custom header before any metadata read; typical SSRF primitives can issue simple GETs but not custom-header PUTs, so the attacker cannot obtain the token and the credential-theft chain breaks.
- **c** ❌ The link-local metadata address is not reachable through security groups, which do not filter link-local instance-metadata traffic, so such a rule has no effect on IMDS access.
- **d** ❌ Static keys are worse: they are long-lived, must be stored on the host, and if leaked cannot be automatically rotated or scoped like instance-role credentials; this increases risk rather than stopping the SSRF path.

**The concept.** IMDSv2 makes metadata access session-oriented: a client must first obtain a token via a PUT with a custom header, then present it on every read, which defeats SSRF primitives limited to simple GET requests.

**Why this is correct.** Requiring IMDSv2 (HttpTokens=required) directly blocks the SSRF-to-credential-theft chain because the attacker cannot issue the token-obtaining custom-header PUT. Static keys are more dangerous, not less. Security groups do not filter the link-local metadata address. WAF does not attach to instances or inspect outbound metadata fetches.

**How to reason it out**

1. Recognize the attack reads instance-role credentials from the metadata service via SSRF.
2. Set instance metadata options to HttpTokens=required (IMDSv2) on the affected instances.
3. Bake the default into AMIs (ImdsSupport v2.0) and set account-level metadata defaults.
4. Verify with AWS Config that no instance still permits IMDSv1.

> **Exam tip:** The immediate fix for SSRF-based EC2 credential theft is enforcing IMDSv2 with HttpTokens=required — never static keys or edge/network controls that do not touch IMDS.

</details>

📖 Learn this topic: [Securing Compute Workloads: EC2, Containers, and Lambda](https://www.savemycert.com/revision/aws-security-specialty/aws-compute-workload-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 10

*Infrastructure Security*

**A security group allows inbound HTTPS to an instance but has no outbound rule permitting the ephemeral port range, yet clients report HTTPS works perfectly. What explains this, and how would the outcome differ if the same allow-inbound-only configuration were enforced with a network ACL instead?** Choose one.

- **a.** Both security groups and network ACLs are stateful, so neither needs an explicit return rule; the behavior is identical.
- **b.** The security group is stateful, so return traffic for the allowed inbound connection is permitted automatically; a network ACL is stateless and would drop the outbound reply unless the ephemeral return-port range is explicitly allowed.
- **c.** The security group works because it evaluates rules in numbered order and stops at the first match, unlike a network ACL.
- **d.** A network ACL would also allow the return traffic automatically because statefulness is a property of the subnet, not the control.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Network ACLs are stateless, not stateful, so this is wrong. The reply would be dropped by a NACL without an explicit outbound ephemeral rule.
- **b** ✅ Statefulness is the core difference: an SG tracks the connection and lets the reply out without an explicit outbound rule, while a NACL evaluates each direction independently and needs an outbound ephemeral allow.
- **c** ❌ Ordered, first-match evaluation describes network ACLs, not security groups. Security groups evaluate all rules and are allow-only.
- **d** ❌ Statefulness belongs to the security group, not the subnet or the NACL. A NACL always requires explicit return-traffic rules.

**The concept.** Security groups are stateful (return traffic for an allowed connection is automatic) and allow-only; network ACLs are stateless, so each direction is evaluated separately and return traffic must be explicitly permitted.

**Why this is correct.** Because the SG is stateful, the HTTPS reply is allowed without any outbound rule, so the connection works. A NACL, being stateless, would need an explicit outbound rule for the ephemeral destination port of the reply, or it would REJECT it. Option a wrongly calls NACLs stateful; option c attributes NACL ordered evaluation to the SG; option d invents subnet-level statefulness that does not exist.

**How to reason it out**

1. Identify that the working control is a stateful security group.
2. Recall that stateful means return traffic for an allowed flow is permitted automatically.
3. Contrast with a network ACL, which is stateless and evaluates each direction independently.
4. Conclude the NACL would drop the reply without an explicit outbound ephemeral rule.

> **Exam tip:** Stateful SG return traffic is automatic; stateless NACLs always need an explicit rule for the ephemeral return ports.

</details>

📖 Learn this topic: [Network Security Controls: SGs, NACLs, Network Firewall, and Egress](https://www.savemycert.com/revision/aws-security-specialty/aws-network-security-controls/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 11

*Identity and Access Management*

**A security engineer enforces MFA by attaching an identity policy that denies all actions when MFA is absent, using the condition "Bool": { "aws:MultiFactorAuthPresent": "false" }. Console users who have not yet enrolled a device are correctly blocked, but a scheduled job running under an IAM user's long-term access keys continues to call APIs unaffected. What is the cause and the fix?** Choose one.

- **a.** Requests signed with long-term access keys omit aws:MultiFactorAuthPresent from the request context, so plain Bool never matches them; switch the operator to BoolIfExists so the absent key is treated as a match and access-key traffic is denied.
- **b.** The deny is measuring the wrong thing; replace aws:MultiFactorAuthPresent with aws:MultiFactorAuthAge so that any credential older than the MFA window is denied.
- **c.** aws:MultiFactorAuthPresent evaluates to true for access keys, so the deny never applies; change the operator to StringEquals to force a case-sensitive comparison.
- **d.** Long-term access keys bypass identity-based policies, so the deny can never reach them; only a service control policy can restrict access-key requests.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ aws:MultiFactorAuthPresent is only populated for temporary credentials. Long-term access keys leave the key out of the context entirely, so a plain Bool comparison finds nothing to evaluate and the deny does not fire. BoolIfExists treats the missing key as satisfying the condition, extending the deny to access-key callers — which is correct because a raw access key can never carry MFA.
- **b** ❌ aws:MultiFactorAuthAge measures how long ago MFA was performed for a session that has MFA; it is also absent for long-term keys and does not solve the exemption. It is a supplement for re-authentication windows, not the fix here.
- **c** ❌ The key is not present at all for access-key requests, not present-and-true. StringEquals is a string operator and would not correct a missing-key evaluation; the boolean IfExists variant is the documented pattern.
- **d** ❌ Access keys do not bypass identity policies — the calling principal's policies are fully evaluated. The BoolIfExists fix works at the identity-policy level; no SCP is required to close the gap.

**The concept.** aws:MultiFactorAuthPresent is only in the request context for temporary credentials. Bool requires the key to exist to match; BoolIfExists treats an absent key as a match, which is what extends an MFA deny to long-term access keys.

**Why this is correct.** Access-key requests carry no MFA context, so plain Bool finds no key and the false comparison never triggers the deny, exempting them silently. BoolIfExists treats the missing key as a match and denies them — the intended posture, since a standalone access key can never present MFA. Option c misdescribes the key as present-and-true and reaches for a string operator. Option b swaps in the age key, which is equally absent for access keys and addresses re-authentication timing, not presence. Option d is factually wrong: identity policies are evaluated for access-key callers, so no SCP is needed.

**How to reason it out**

1. Recognize that aws:MultiFactorAuthPresent is populated only for temporary (STS) credentials.
2. Understand that long-term access-key requests omit the key, so plain Bool cannot evaluate to a match.
3. Replace Bool with BoolIfExists so a missing key is treated as satisfying the false comparison.
4. Keep a NotAction carve-out for the self-service MFA-enrollment actions so users can still enroll a device.

> **Exam tip:** Enforce MFA with BoolIfExists on aws:MultiFactorAuthPresent — plain Bool leaves long-term access-key traffic unrestricted because those requests carry no MFA context.

</details>

📖 Learn this topic: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 12

*Identity and Access Management*

**After rolling out an account-wide policy that denies every action when MFA is not present, the security team finds that brand-new IAM users can no longer enroll an MFA device — they are locked out before they can add one. Which change fixes the bootstrap problem while keeping the MFA requirement intact for everything else?** Choose one.

- **a.** Change the condition operator from BoolIfExists to Bool so that first-time users are exempt until they enroll.
- **b.** Grant new users the AdministratorAccess managed policy temporarily so they can enroll, then remove it after they add a device.
- **c.** Add a NotAction to the deny statement that exempts the self-service MFA actions (such as iam:CreateVirtualMFADevice, iam:EnableMFADevice, iam:ResyncMFADevice, iam:ListMFADevices) plus iam:GetUser, so a user without MFA can still enroll a device.
- **d.** Move the MFA deny into a permissions boundary instead of an identity policy so the enrollment actions fall outside the ceiling.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Reverting to Bool would silently exempt all long-term access-key traffic from the MFA requirement — a far larger hole than the enrollment problem, and it still would not carve out the specific enrollment actions cleanly.
- **b** ❌ The deny overrides any allow, so full admin access would still be blocked while MFA is absent, and handing out admin to bootstrap MFA is a large, unnecessary privilege grant.
- **c** ✅ A NotAction on the MFA deny leaves the enrollment actions (and the read needed to reach them) reachable without MFA, so a new user can register a device and then satisfy the condition for everything else. This is the documented self-service MFA pattern.
- **d** ❌ A permissions boundary is a ceiling that also cannot distinguish enrollment actions without the same NotAction carve-out; relocating the same deny does not create a bootstrap path and adds no benefit here.

**The concept.** The canonical enforce-MFA policy pairs a broad deny-when-MFA-absent statement with a NotAction that exempts exactly the actions a user needs to enroll their first device.

**Why this is correct.** The NotAction carve-out lets an unenrolled user reach the MFA-management APIs (and the iam:GetUser read they depend on) while everything else stays denied until MFA is present. Granting AdministratorAccess (b) is both blocked by the deny and wildly over-privileged. Reverting to Bool (c) reopens the access-key exemption the team just closed. Moving the deny into a boundary (d) still needs the same carve-out and solves nothing.

**How to reason it out**

1. Keep the deny-all-when-MFA-absent statement with BoolIfExists.
2. Add a NotAction listing the self-service MFA-enrollment actions plus iam:GetUser and iam:ListMFADevices.
3. Attach a companion allow granting those enrollment actions so the user can actually call them.
4. Verify a fresh user can enroll a device and then perform normal actions once MFA is present.

> **Exam tip:** Pair the MFA deny with a NotAction exempting the MFA-enrollment actions — otherwise the policy locks new users out of the very device they need to add.

</details>

📖 Learn this topic: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 13

*Identity and Access Management*

**A security engineer is documenting how AWS evaluates a request that touches an account in an AWS Organization, with an identity policy, a resource policy, an SCP, a permissions boundary, and a session policy all in play. Which statement correctly describes the evaluation logic?** Choose one.

- **a.** Permissions boundaries and SCPs can grant permissions that the identity policy lacks, as long as no deny is present.
- **b.** The most specific policy wins: whichever policy names the exact resource ARN overrides the others regardless of Effect.
- **c.** Identity-based policies are evaluated first, and if they allow the action, no other policy type can deny it.
- **d.** AWS first checks all policies for an explicit deny (which ends evaluation), then the request must be permitted by the SCPs/RCPs, be granted by a resource-based or identity-based policy, and also fall within the permissions boundary and session policy; anything not explicitly allowed is implicitly denied.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Boundaries and SCPs never grant anything — they are ceilings that can only filter. Only identity-based and resource-based policies grant.
- **b** ❌ IAM has no most-specific-wins rule; an explicit deny in any policy overrides all allows regardless of how specific another policy is.
- **c** ❌ An explicit deny in an SCP, resource policy, boundary, or session policy still overrides an identity-policy allow; identity policies are not evaluated in privileged isolation.
- **d** ✅ This captures the chain accurately: explicit deny anywhere wins, organization ceilings and the boundary/session policy are filters the request must survive, at least one granting policy must allow it, and the default is implicit deny.

**The concept.** IAM evaluation: explicit deny first (ends evaluation), then the request must pass the SCP/RCP ceilings, be granted by an identity- or resource-based policy, and fall within any permissions boundary and session policy, with implicit deny as the default.

**Why this is correct.** Option d states the full chain and the grant-versus-filter distinction correctly. There is no most-specific-wins rule (b). Identity-policy allows are not immune to denies elsewhere (c). Boundaries and SCPs cannot grant (d).

**How to reason it out**

1. Check every applicable policy for an explicit deny — any match ends evaluation.
2. Verify SCPs/RCPs on the OU path allow the action.
3. Confirm at least one of the identity-based or resource-based policies grants it.
4. Confirm the action falls within any permissions boundary and session policy.

> **Exam tip:** Explicit deny beats everything; SCPs, RCPs, boundaries, and session policies are ceilings that only filter; only identity- and resource-based policies grant.

</details>

📖 Learn this topic: [IAM Policy Evaluation and Authorization Strategies on AWS](https://www.savemycert.com/revision/aws-security-specialty/aws-iam-policy-evaluation-authorization/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 14

*Identity and Access Management*

**A large enterprise runs more than 200 accounts in AWS Organizations. The security team is spending significant effort tracking a separate root user password and MFA device for every member account, and worries these credentials are an unmanaged attack surface. They still need a way to perform the rare root-only tasks. Which approach best addresses this?** Choose one.

- **a.** Store each member account's root credentials in AWS Secrets Manager and rotate them automatically on a schedule.
- **b.** Configure IAM Identity Center permission sets to replace each member account's root user with a federated administrator.
- **c.** Enable centralized root access management in AWS Organizations to remove root user credentials from member accounts, and perform the remaining root-only tasks through short-lived, task-scoped privileged root sessions from the management or a delegated administrator account.
- **d.** Attach an SCP that denies all actions to the root user in every member account, eliminating the need to manage root credentials.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Rotating and vaulting root credentials still leaves them existing and reachable; it manages the surface rather than removing it, which is exactly the pain the team wants to eliminate.
- **b** ❌ Permission sets provision IAM roles for workforce access; they neither remove the root user nor perform root-only tasks, which no IAM role can do. Root and Identity Center solve different problems.
- **c** ✅ Centralized root access management deletes long-term root credentials from member accounts entirely — a credential that does not exist cannot be phished — while still allowing the handful of genuine root-only tasks via short-lived privileged sessions initiated centrally.
- **d** ❌ An SCP that denies everything to root would block even the legitimate root-only tasks (like recovering from a resource policy lockout) and does not remove or centralize the credentials, which still exist and must be secured.

**The concept.** Centralized root access management is an AWS Organizations feature that removes root credentials from member accounts and lets an authorized central account perform residual root-only tasks via short-lived privileged sessions.

**Why this is correct.** Removing member-account root credentials shrinks the attack surface to nothing for those accounts while preserving a path to the rare root-only operations. A deny-all SCP (b) would also block the legitimate root tasks and leaves the credentials in place. Identity Center (c) cannot perform root-only actions. Vaulting and rotating (d) still leaves live root credentials to defend.

**How to reason it out**

1. Recognize the pain point: per-account root credentials at scale are an unmanaged attack surface.
2. Enable centralized root access management so member accounts have no standing root credentials.
3. Use the management or delegated administrator account to launch short-lived privileged root sessions for the rare root-only tasks.
4. Alarm on any privileged root session use as a detective control.

> **Exam tip:** At organization scale, centralized root access management removes member-account root credentials outright and performs root-only tasks through short-lived central privileged sessions.

</details>

📖 Learn this topic: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 15

*Data Protection*

**A public website served through an Application Load Balancer used a certificate that AWS Certificate Manager (ACM) issued with DNS validation. Renewal has worked automatically for two years. After the team migrated the domain to a new hosted zone, the certificate expired and users now see trust errors. What is the root cause?** Choose one.

- **a.** ACM certificates have a hard two-year maximum lifetime and must be manually re-requested once that period elapses.
- **b.** Moving the domain to a new hosted zone changed the certificate to email validation, which requires an approver to click a link at each renewal.
- **c.** The ALB stopped presenting the certificate because moving the zone detached it from the listener, so the browser fell back to an expired cached copy.
- **d.** The DNS validation CNAME record was not carried over to the new hosted zone, so ACM could no longer re-validate the domain and managed renewal silently failed.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ There is no two-year cap that forces manual re-request. ACM renews public certificates automatically as long as they remain in use and can still be validated, so the coincidental two-year mark is a distractor, not the cause.
- **b** ❌ Changing a hosted zone does not convert a DNS-validated certificate to email validation. The validation method is fixed when the certificate is requested; the failure is the absent CNAME, not a method switch.
- **c** ❌ A hosted-zone migration does not detach a certificate from an ALB listener, and browsers do not serve an expired certificate from cache. The observable expiry points squarely at a failed renewal caused by the missing validation record.
- **d** ✅ ACM managed renewal re-checks the validation CNAME on every renewal. If the record is missing after a zone migration, ACM cannot re-validate ownership and renewal fails without any manual action to alert the team. Restoring the identical CNAME lets managed renewal proceed.

**The concept.** ACM managed renewal for DNS-validated public certificates depends on the validation CNAME remaining published; deleting or failing to migrate it breaks automatic renewal.

**Why this is correct.** Managed renewal re-validates domain ownership by re-reading the CNAME ACM created. A zone migration that omits the record removes ACM's ability to validate, so the certificate expires with no manual event to flag it — the classic silent outage. Option a invents a lifetime cap. Option b wrongly claims the validation method changed. Option c misdescribes both ALB behaviour and browser caching.

**How to reason it out**

1. Confirm the certificate is ACM-issued and DNS-validated, not imported.
2. Check the current hosted zone for the ACM validation CNAME record.
3. Republish the exact CNAME record ACM created so ownership can be re-validated.
4. Add the DaysToExpiry CloudWatch metric or the acm-certificate-expiration-check Config rule to catch future renewal failures early.

> **Exam tip:** DNS-validated ACM certificates auto-renew only while the validation CNAME stays published — a zone migration that drops the record causes a silent expiry.

</details>

📖 Learn this topic: [Data in Transit on AWS: TLS, ACM, and End-to-End Encryption Design](https://www.savemycert.com/revision/aws-security-specialty/aws-data-in-transit-tls-acm/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 16

*Data Protection*

**A company imported a third-party TLS certificate into ACM and attached it to a CloudFront distribution. Eleven months later the certificate expired and the distribution began returning TLS errors, even though other ACM-issued certificates in the account renewed on their own. Which statement explains the outage and the correct remediation?** Choose one.

- **a.** The certificate expired because CloudFront caps imported certificate validity at one year; request an ACM-issued certificate instead to lift the cap.
- **b.** ACM never renews imported certificates; the team must obtain a new certificate from the third party and import it again before the current one expires.
- **c.** CloudFront requires imported certificates to live in the same Region as the distribution's origin, and the Region mismatch caused the expiry.
- **d.** Imported certificates renew automatically only if DNS validation is added afterward; the fix is to attach a validation CNAME to the imported certificate.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ CloudFront does not impose a one-year cap on imported certificates; validity comes from the issuing CA. Switching to an ACM-issued public certificate is good advice, but the stated cap is fabricated.
- **b** ✅ Managed renewal applies only to certificates ACM itself issues. Imported certificates are the customer's responsibility, so ACM takes no renewal action — you must import a replacement yourself and monitor expiry.
- **c** ❌ CloudFront requires certificates in us-east-1, but a Region placement issue would block association, not cause a mid-life expiry. The cause is the absence of managed renewal for imported certificates.
- **d** ❌ Imported certificates are not validated or renewed by ACM at all, and you cannot bolt DNS-managed renewal onto them. The remediation is re-importing a fresh certificate, not adding a CNAME.

**The concept.** ACM performs managed renewal only for certificates it issues. Imported certificates never auto-renew and must be replaced manually before expiry.

**Why this is correct.** Because ACM does not control the private key provenance or CA of an imported certificate, it cannot renew it — expiry is inevitable unless you re-import. Option d invents a way to add managed renewal to an import. Option c confuses an association-time Region rule with a renewal failure. Option a fabricates a CloudFront validity cap.

**How to reason it out**

1. Recognize the certificate was imported, not ACM-issued.
2. Understand that ACM excludes imported certificates from managed renewal.
3. Obtain a fresh certificate from the third-party CA and import it before expiry.
4. Track expiry with the DaysToExpiry metric or the acm-certificate-expiration-check Config rule, or migrate to an ACM-issued public certificate for automatic renewal.

> **Exam tip:** Imported ACM certificates never auto-renew — you own their replacement and monitoring; migrating to an ACM-issued certificate restores managed renewal.

</details>

📖 Learn this topic: [Data in Transit on AWS: TLS, ACM, and End-to-End Encryption Design](https://www.savemycert.com/revision/aws-security-specialty/aws-data-in-transit-tls-acm/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 17

*Data Protection*

**A security team must encrypt an S3 bucket with a key whose policy they can edit, whose rotation they control, and that they can revoke to instantly cut off access to the data. Which KMS key type meets all three requirements?** Choose one.

- **a.** A customer managed key, which is the only key type with an editable key policy, controllable rotation, and the ability to revoke access by disabling the key.
- **b.** An AWS managed key with a custom key policy attached to override its defaults.
- **c.** An AWS managed key such as aws/s3, because it is visible in your account and logs to CloudTrail.
- **d.** An AWS owned key, since it is free and requires no key management overhead.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Only customer managed keys let you edit the key policy, opt into and control rotation, create grants, and disable or schedule deletion to revoke access. All three stated requirements are exclusive to customer managed keys.
- **b** ❌ AWS managed key policies are not editable — you cannot attach a custom key policy to override them. Editable policy is a property only of customer managed keys.
- **c** ❌ AWS managed keys are visible and log to CloudTrail, but you cannot edit their key policy or control their rotation, and you cannot disable them to revoke access. They fail all three control requirements.
- **d** ❌ AWS owned keys live in AWS-internal accounts; you cannot see, audit, edit, rotate, or revoke them. They provide the least control of any key type.

**The concept.** Customer managed keys are the only KMS keys with editable policies, controllable rotation, grants, deletion, and cross-account use; AWS managed and AWS owned keys lack these controls.

**Why this is correct.** The requirements for policy editing, rotation control, and revocation by disabling are all exclusive to customer managed keys. AWS managed keys (b, d) have fixed policies and rotation and cannot be disabled by you; AWS owned keys (c) are invisible and uncontrollable.

**How to reason it out**

1. List the requirements: editable policy, controllable rotation, revocable access.
2. Eliminate AWS owned keys — no visibility or control.
3. Eliminate AWS managed keys — fixed policy and rotation, not disableable by you.
4. Choose a customer managed key and configure its policy, rotation, and lifecycle.

> **Exam tip:** Editable policy, controllable rotation, and revocable access mean a customer managed key — AWS managed and AWS owned keys give you none of those.

</details>

📖 Learn this topic: [Encryption at Rest on AWS: KMS Keys, Key Policies, and Service Integration](https://www.savemycert.com/revision/aws-security-specialty/aws-encryption-at-rest-kms/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 18

*Data Protection*

**A team stores an Amazon RDS for PostgreSQL database password in AWS Systems Manager Parameter Store as a SecureString. A new security requirement mandates that the database password rotate automatically every 30 days with no custom code to maintain. Which change meets the requirement with the least operational effort?** Choose one.

- **a.** Keep the value in Parameter Store SecureString and attach a parameter policy with an expiration action so the value rotates when it expires.
- **b.** Enable automatic KMS key rotation on the customer managed key that encrypts the SecureString so the credential is refreshed yearly.
- **c.** Keep the value in Parameter Store SecureString and schedule an EventBridge rule that invokes a custom Lambda you write to change the password.
- **d.** Move the credential to AWS Secrets Manager and enable rotation with the managed RDS rotation function on a 30-day schedule.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Parameter Store has no native rotation. Advanced-tier parameter policies can send expiration notifications, but expiration deletes the parameter or alerts you — it never generates and applies a new database password.
- **b** ❌ KMS key rotation rotates the encryption key material, not the plaintext database password. The stored credential value is unchanged and the database still accepts the same password.
- **c** ❌ This works but requires you to build and maintain the rotation Lambda and its four-step logic yourself — the opposite of least effort when Secrets Manager already ships a managed RDS rotator.
- **d** ✅ Secrets Manager provides built-in rotation, and for Amazon RDS it supplies a managed rotation Lambda you configure rather than write. A rotation schedule of 30 days satisfies the mandate with no custom code.

**The concept.** Automatic credential rotation is a Secrets Manager capability. Parameter Store SecureString encrypts values but has no rotation engine; for RDS, Secrets Manager even supplies the rotation function.

**Why this is correct.** Migrating to Secrets Manager and turning on the managed RDS rotator meets the 30-day automatic-rotation mandate with configuration only. Option a confuses parameter expiration policies with rotation — they notify or delete, never re-credential. Option c satisfies the outcome but forces you to write and own the rotation code, more effort than the managed rotator. Option b rotates KMS key material, which has nothing to do with the database password value.

**How to reason it out**

1. Identify that the requirement is automatic rotation of a credential, which Parameter Store cannot do natively.
2. Recognize Secrets Manager as the service with built-in rotation.
3. Because the target is Amazon RDS, select the AWS-supplied managed rotation function instead of a custom Lambda.
4. Set the rotation schedule to 30 days on the secret.

> **Exam tip:** If a requirement says a credential must rotate automatically, the answer is Secrets Manager — Parameter Store SecureString has no rotation, and for RDS/Redshift/DocumentDB the rotation function is managed for you.

</details>

📖 Learn this topic: [Protecting Secrets, Confidential Data, and Cryptographic Key Material](https://www.savemycert.com/revision/aws-security-specialty/aws-secrets-keys-confidential-data/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 19

*Security Foundations and Governance*

**A security architect is designing a new multi-account environment and must choose the primary mechanism to contain the blast radius of a compromised workload. Which statement best captures why AWS treats placing workloads in separate AWS accounts as a security control?** Choose one.

- **a.** Cross-account access is denied by default, so a compromise inside one account cannot reach resources in another account unless both sides explicitly grant access; the account boundary keeps working even when controls inside the account are misconfigured.
- **b.** Placing all workloads in one large account with separate VPCs provides the same isolation as separate accounts while simplifying billing.
- **c.** Separate accounts are only an organizational convenience for billing and service quotas and provide no security isolation beyond VPC boundaries.
- **d.** An IAM policy attached at the account level automatically applies to every other account in the organization, giving one place to define isolation.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The account is the strongest isolation boundary AWS offers because the default is deny across accounts. That property survives internal misconfiguration, which is exactly why account separation is a blast-radius control, not just an organizational convenience.
- **b** ❌ VPC boundaries operate inside an account and can be bridged by misconfigured IAM or resource policies. A single large account shares one blast radius; separate accounts do not, so VPC separation is not equivalent to account separation.
- **c** ❌ This understates the account boundary. Beyond clean billing and quotas, the default cross-account deny is a genuine security isolation the exam expects you to reason about before finer-grained controls.
- **d** ❌ IAM policies operate inside a single account and do not span accounts. Organization-wide guardrails come from SCPs and RCPs attached to OUs, not from an account-level IAM policy that magically applies everywhere.

**The concept.** The AWS account is the strongest isolation boundary because cross-account access is denied by default and cannot be undone by misconfiguration inside an account.

**Why this is correct.** Option a states the core property: no principal in one account can touch another account unless both sides explicitly agree, so account separation contains blast radius even when internal controls fail. Option d is wrong because IAM policies never span accounts. Option b is wrong because VPCs are an in-account boundary that shares one account's blast radius. Option c dismisses a real security property as mere convenience.

**How to reason it out**

1. Recognize that the requirement is blast-radius containment for a compromised workload.
2. Recall that cross-account access is default-deny and requires explicit two-sided agreement.
3. Conclude that the account boundary keeps isolating even when in-account IAM or VPC controls are misconfigured.
4. Choose account separation as the primary control, then layer finer-grained controls inside each account.

> **Exam tip:** When a scenario asks how to contain the impact of a compromise, the specialty-level answer starts with account separation because cross-account access is denied by default.

</details>

📖 Learn this topic: [AWS Organizations, SCPs, and Control Tower: Multi-Account Security Strategy](https://www.savemycert.com/revision/aws-security-specialty/aws-organizations-multi-account-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 20

*Security Foundations and Governance*

**Why does AWS treat using infrastructure as code (IaC) with CloudFormation as a security practice rather than merely automation?** Choose one.

- **a.** IaC eliminates the need for IAM permissions because CloudFormation bypasses IAM during deployment.
- **b.** CloudFormation encrypts all resources it creates by default, removing the need for KMS keys.
- **c.** Templates are automatically scanned and remediated by GuardDuty before deployment.
- **d.** Templates become versioned, peer-reviewed security artifacts with a full change history, so security controls are defined and reviewed in code rather than configured inconsistently by hand in the console.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ CloudFormation still acts under IAM permissions (the caller's or a service role's). It never bypasses IAM; that would be a serious security hole.
- **b** ❌ CloudFormation does not silently encrypt everything by default, and it does not remove the need for KMS. This misstates what IaC provides.
- **c** ❌ GuardDuty is a threat-detection service and does not scan or remediate templates. Pre-deployment scanning is done by tools like cfn-lint and CloudFormation Guard.
- **d** ✅ IaC makes consistency a security property: the template is where security is defined, reviewed, and versioned, giving pull-request review, change history, and rollback to a known-good configuration.

**The concept.** IaC turns infrastructure into versioned, reviewable security artifacts, making consistency and review a security property rather than a manual chore.

**Why this is correct.** Option d captures the security value: review, versioning, history, and rollback. Option b invents automatic encryption. Option a falsely claims IAM is bypassed. Option c assigns template scanning to GuardDuty, which does no such thing.

**How to reason it out**

1. Recognize that inconsistent, hand-built infrastructure is a security risk.
2. Move resource definitions into version-controlled CloudFormation templates.
3. Apply pull-request review, change history, and rollback to those templates.
4. Treat the template, not the console, as the place security is defined and reviewed.

> **Exam tip:** IaC is a security practice because templates are versioned, peer-reviewed artifacts that make security consistent and auditable, with rollback to known-good state.

</details>

📖 Learn this topic: [Secure IaC Deployment: CloudFormation, StackSets, and Service Catalog](https://www.savemycert.com/revision/aws-security-specialty/aws-secure-deployment-strategy-iac/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

[← Back to the SCS-C03 study guide](README.md)
