# SCS-C03 Sample Questions with Answers

20 worked practice questions for the **AWS Certified Security – Specialty (SCS-C03)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SCS-C03 practice questions](https://www.savemycert.com/practice/aws-security-specialty/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide) on SaveMyCert.

## Question 1

*Detection*

**A security tooling account is the AWS Security Hub CSPM delegated administrator for 120 accounts in four Regions. Production OUs must run the AWS Foundational Security Best Practices and CIS standards; the sandbox OU must run only the foundational standard with several controls turned off. An account that moves between OUs must pick up its new settings with no per-account work. What should the team do?** Choose one.

- **a.** Switch to central configuration and, from the home Region, associate a separate configuration policy with each OU.
- **b.** Keep local configuration and deploy the standards to each OU with a CloudFormation StackSet from the tooling account.
- **c.** Keep local configuration and, in each Region, turn on auto-enable of the default standards for new member accounts.
- **d.** Switch to central configuration and, from the management account, associate a separate configuration policy with each OU.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Central configuration lets the delegated administrator create configuration policies in the home Region and associate them with OUs; an account inherits the policy of the OU it sits in, so a move between OUs changes its settings with no per-account work, across the home and linked Regions.
- **b** ❌ StackSets push per-account resources that each account still owns and can change; the accounts stay self-managed, so drift is possible and the setup is far heavier than policy inheritance.
- **c** ❌ Local configuration auto-enable only applies the default standards to new accounts in the current Region; it cannot vary standards or controls by OU and does nothing for existing accounts that move.
- **d** ❌ Configuration policies are created and associated only by the Security Hub CSPM delegated administrator in its home Region, not by the Organizations management account.

**The concept.** In Security Hub CSPM, central configuration lets the delegated administrator define configuration policies (service on/off, standards, controls, control parameters) in the home Region and associate them with the root, OUs or accounts; policies take effect in the home Region and all linked Regions, and accounts inherit the policy of their closest parent.

**Why this is correct.** Different settings per OU, applied automatically when accounts move, is exactly what configuration policy inheritance provides. Local configuration can only auto-enable the default standards for new accounts in one Region, so it can neither tailor the sandbox OU nor follow OU moves. The management account cannot author configuration policies; only the delegated administrator can, from the home Region. (The management account can attach Security Hub CSPM declarative policies in AWS Organizations, the newer mechanism AWS now recommends, but those replace central configuration rather than being used alongside it, and no option here uses them.) StackSets can deploy standards, but the accounts remain self-managed and each holds its own copy of the settings. Central configuration also requires cross-Region aggregation with the home Region set first, which is why the policies are authored there.

**How to reason it out**

1. Note the requirement: different standards and controls per OU, following accounts that move.
2. Recall that only configuration policies, created by the delegated administrator in the home Region, are associated with OUs and inherited.
3. Rule out local configuration: it affects only new accounts in the current Region with the default standards.
4. Rule out the management account as the author: central configuration APIs belong to the delegated administrator.

> **Exam tip:** Per-OU Security Hub CSPM settings that follow account moves = central configuration policies, authored by the delegated administrator in the home Region.

</details>

📖 Learn this topic: [Designing Security Monitoring and Alerting Across an AWS Organization](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-alerting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 2

*Detection*

**A security tooling account is the AWS Security Hub CSPM delegated administrator for 40 member accounts. Cross-Region aggregation is on, with us-east-1 as the home Region and eu-west-1 and ap-southeast-2 linked. The team needs EventBridge rules that page on-call for critical findings and ticket the rest, for findings raised in any account and any of the three Regions, with the fewest rule copies. Where should the rules be created?** Choose one.

- **a.** In each of the 40 member accounts, in us-east-1 only.
- **b.** In the delegated administrator account, in all three Regions.
- **c.** In the delegated administrator account, in us-east-1 only.
- **d.** In each of the 40 member accounts, in all three Regions.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Member accounts only see events for their own findings; this needs 40 copies, and the linked-Region findings of a member are aggregated to the administrator, not to the member.
- **b** ❌ This works, but the rules in eu-west-1 and ap-southeast-2 duplicate what the home Region already receives through aggregation, so it is not the fewest copies.
- **c** ✅ The administrator account receives finding events for its member accounts, and the home Region receives events for findings replicated from the linked Regions, so one set of rules in one account and one Region covers everything.
- **d** ❌ This covers every finding, but with 120 copies of the rules it is the opposite of the fewest rule copies.

**The concept.** Security Hub CSPM sends every new or updated finding to EventBridge as a "Security Hub Findings - Imported" event. An administrator account's event feed includes its member accounts' findings, and the home (aggregation) Region's feed includes findings from the linked Regions.

**Why this is correct.** Two facts combine here. First, the administrator account sees finding events for all member accounts, so rules do not need to exist in each member. Second, with cross-Region aggregation the home Region's event feed carries findings from the linked Regions in near real time, so rules do not need to exist in each Region. One set of rules in the administrator account in us-east-1 therefore covers every account and Region. Creating rules in the other Regions too still works but duplicates coverage; rules in member accounts multiply the copies.

**How to reason it out**

1. Ask which account sees events for every member: the Security Hub CSPM administrator account.
2. Ask which Region sees events for every Region: the home Region, once aggregation links the others.
3. Combine the two: one rule set, administrator account, home Region.
4. Reject the options that still work but multiply rule copies by Region or by account.

> **Exam tip:** Security Hub CSPM alerting rules go in the administrator account in the home Region; aggregation already brings every account and linked Region there.

</details>

📖 Learn this topic: [Designing Security Monitoring and Alerting Across an AWS Organization](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-alerting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 3

*Detection*

**A company with 40 AWS accounts in AWS Organizations must record control-plane API activity from every current account and every account created later, delivered as native CloudTrail JSON log files to one S3 bucket in its log archive account. Account administrators must not be able to stop logging for their own accounts, and no per-account setup is allowed. Which design meets these requirements?** Choose one.

- **a.** Create a CloudTrail Lake organization event data store in the management account that retains the management events.
- **b.** Create a multi-Region organization trail in the management account, delivering to the S3 bucket in the log archive account.
- **c.** Enable Amazon Security Lake for the organization with CloudTrail management events as a source, stored in the log archive account.
- **d.** Deploy a multi-Region trail to each account with an auto-deploying StackSet, delivering to the log archive bucket.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ An organization event data store covers every account, but events live in the Lake store for SQL queries; it does not deliver JSON log files to an S3 bucket.
- **b** ✅ An organization trail applies to every existing and future member account, delivers CloudTrail JSON files to one bucket, and member accounts can see it but cannot stop, modify or delete it.
- **c** ❌ Security Lake collects CloudTrail events org-wide, but it stores them normalized to OCSF in Parquet, not as native CloudTrail JSON log files.
- **d** ❌ Auto-deployment covers new accounts, but each trail is an ordinary trail inside the member account, so that account's administrators can call StopLogging or delete it.

**The concept.** An organization trail, created from the management account or a CloudTrail delegated administrator, logs every existing and future member account to one bucket, and member accounts cannot stop, modify or delete it.

**Why this is correct.** Four requirements decide this: every current account, every future account, native JSON files in one bucket, and no member opt-out. Only the organization trail meets all four. The StackSet design reaches new accounts automatically, which makes it tempting, but the trails it creates belong to the member accounts and their administrators can stop them. Security Lake and a CloudTrail Lake event data store both cover the whole organization, but neither delivers native CloudTrail JSON log files to S3 — Security Lake writes OCSF Parquet and CloudTrail Lake keeps events in its own store.

**How to reason it out**

1. List the hard constraints: all current and future accounts, JSON files in one bucket, no member opt-out.
2. Eliminate anything that stores events in another format or store (Security Lake, CloudTrail Lake).
3. Of the trail-based designs, ask who owns the trail: a member-account trail can be stopped by that account's administrators.
4. Choose the organization trail from the management account (or delegated administrator) delivering to the log archive bucket.

> **Exam tip:** Org-wide, future-proof, central and not stoppable by members: that is an organization trail, not trails deployed into each account.

</details>

📖 Learn this topic: [Designing Security Logging Solutions: CloudTrail, Flow Logs, Central Archives](https://www.savemycert.com/revision/aws-security-specialty/aws-security-logging-solutions/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 4

*Incident Response*

**A company runs 40 accounts in AWS Organizations. In the last incident, responders waited three hours while an administrator wrote IAM permissions in the affected account. Responders work from a security tooling account and must now be able to investigate and contain in a member account within minutes, with no long-term credentials and no standing administrator rights. What should the security team do?** Choose one.

- **a.** Use a StackSet to deploy a role with investigation and containment permissions to each account, trusting the security tooling account.
- **b.** Create an IAM Identity Center permission set that an administrator assigns to responders for the affected account when an incident opens.
- **c.** Use a StackSet to create an IAM user per responder in each account, with investigation and containment permissions attached.
- **d.** Use a StackSet to deploy a role with the AdministratorAccess policy to each account, trusting the security tooling account.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The role exists before the incident, so responders assume it in minutes; it carries only investigation reads and targeted containment actions; it issues temporary credentials; and each AssumeRole call is recorded in CloudTrail, so every responder action is attributable.
- **b** ❌ Identity Center gives temporary credentials, but the assignment is made by an administrator after the incident opens, which is the delay the team is trying to remove. The permission set would need to be assigned in advance.
- **c** ❌ Pre-provisioned and scoped, but IAM users authenticate with passwords or long-term access keys, and 40 copies of every responder identity multiply the credentials an attacker can steal. The requirement rules out long-term credentials.
- **d** ❌ Fast and cross-account, but it is standing administrator access in every account: whoever compromises a responder identity can do anything anywhere. The requirement rules out standing administrator rights.

**The concept.** Responder access is a preparation control: a least-privilege incident response role in every account, deployed as code (for example with CloudFormation StackSets) and assumable from a central security tooling account.

**Why this is correct.** The deciding facts are timing and scope. Access that is created during the incident (an administrator assigning a permission set) repeats the three-hour delay. Access that is ready but over-broad (AdministratorAccess) turns one compromised responder into an organization-wide compromise. IAM users are ready and can be scoped, but they bring long-term credentials. The pre-deployed scoped role satisfies all three constraints and leaves a CloudTrail record of each assumption.

**How to reason it out**

1. List the constraints: minutes to access, no long-term credentials, no standing administrator rights.
2. Reject any design that grants access after the incident opens.
3. Reject designs that use IAM users (long-term credentials) or AdministratorAccess (standing admin).
4. Choose a pre-deployed role with investigation reads plus targeted containment actions, trusted by the security tooling account.

> **Exam tip:** Provision responder roles before the incident: least privilege, deployed to every account, assumed cross-account with temporary credentials.

</details>

📖 Learn this topic: [Design and Test an AWS Incident Response Plan (SCS-C03)](https://www.savemycert.com/revision/aws-security-specialty/aws-incident-response-plan/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 5

*Incident Response*

**A security architect is documenting an incident response plan aligned with the AWS Security Incident Response Guide. During which phase should the team create scoped responder IAM roles, stand up a dedicated forensics account, and register security contacts on every account?** Choose one.

- **a.** Post-incident activity
- **b.** Containment, eradication, and recovery
- **c.** Preparation
- **d.** Detection and analysis

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Post-incident work is root-cause analysis and control iteration after the event; the forensics account and responder roles were needed long before this point.
- **b** ❌ This phase executes the response using pre-staged roles and accounts. Creating IAM permissions or a forensics account here is slow and, if IAM itself is compromised, potentially dangerous.
- **c** ✅ Provisioning responder access, staging a forensics account, and registering contacts are all preparation activities — they must be in place before any event so responders are not building access mid-incident.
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

## Question 6

*Incident Response*

**A GuardDuty Backdoor:EC2/C&CActivity.B finding names a production EC2 instance with two EBS volumes. The responder has already swapped it to an isolation security group and moved it out of its Auto Scaling group. Legal counsel says the disk contents may be needed in court. Which action should the responder take next?** Choose one.

- **a.** Stop the instance so its disk state is frozen, then snapshot both EBS volumes while it is stopped.
- **b.** Patch the exploited package with Systems Manager Patch Manager, then snapshot both EBS volumes.
- **c.** Run an antivirus scan on the instance through Systems Manager Run Command to locate the backdoor binary.
- **d.** Snapshot both EBS volumes while the instance keeps running, before anything else is done on it.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Stopping loses the instance's memory (and any instance-store data) and runs shutdown scripts that write to disk; the snapshot must come before any stop.
- **b** ❌ Patching is eradication. It overwrites the vulnerable files and logs on the disk before the evidence has been captured.
- **c** ❌ The scan writes files, updates signatures and changes access times on the disk; anything run on the box before the disk is captured alters the evidence it is meant to find.
- **d** ✅ EBS snapshots are point-in-time and can be taken from a running instance; taking them first preserves the disk as the attacker left it and gives the defensible baseline every later step is compared with.

**The concept.** After containment, evidence is captured before any action that changes the instance: EBS snapshots of the running instance come first; scanning, patching, stopping and terminating come later.

**Why this is correct.** The instance is already isolated and safe from Auto Scaling, so the next step is evidence capture. A snapshot of a running instance's volumes records the disk exactly as it is now. Every tempting alternative changes state first: an antivirus scan writes to the disk and touches file metadata, patching overwrites the files that show how the attacker got in, and stopping the instance destroys memory and triggers shutdown writes. Stopping first feels like it 'freezes' the disk, but it gives up volatile evidence for no gain because snapshots do not need a stopped instance.

**How to reason it out**

1. Note that containment (isolation, Auto Scaling) is already done.
2. Ask which option captures evidence without changing the instance.
3. Recall that EBS snapshots work on a running instance.
4. Reject scanning and patching (they write to disk) and stopping (loses memory, adds shutdown writes).

> **Exam tip:** Contain, then snapshot the running instance's volumes before you scan, patch, stop or terminate anything.

</details>

📖 Learn this topic: [Responding to AWS Security Events: Compromised EC2, Credentials, and S3](https://www.savemycert.com/revision/aws-security-specialty/aws-security-incident-response/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 7

*Infrastructure Security*

**A company exposes a public HTTPS API through an internet-facing Network Load Balancer whose TLS listeners forward to EC2 instances. An OWASP Top 10 assessment requires AWS WAF managed rules to inspect every request. The platform team will not change the load balancer type or its targets this quarter. What should the security engineer do?** Choose one.

- **a.** Subscribe to Shield Advanced for the NLB Elastic IPs and turn on automatic application layer mitigation.
- **b.** Create a Regional web ACL with the Core rule set and associate it with the Network Load Balancer.
- **c.** Put a CloudFront distribution in front of the NLB and associate a global web ACL with the distribution.
- **d.** Replace the NLB with an Application Load Balancer and associate a Regional web ACL with the new ALB.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Elastic IP protections get network and transport layer mitigation, not OWASP request inspection. Automatic application layer mitigation applies only to CloudFront and ALB protections through a web ACL, and it is now legacy: Since 26 March 2026 the AWS WAF Anti-DDoS managed rule group is the default HTTP flood protection and supersedes this legacy Shield Advanced feature (new Shield Advanced customers must ask AWS Support for it).
- **b** ❌ AWS WAF does not support Network Load Balancers as an associated resource, Regional scope or not. An NLB works at layer 4 and offers WAF no HTTP request to inspect.
- **c** ✅ CloudFront is a supported WAF insertion point and can use the NLB as its custom origin, so a CloudFront-scope web ACL inspects every HTTP request before it reaches the unchanged NLB and instances.
- **d** ❌ An ALB is a supported WAF resource and this would work technically, but it changes the load balancer type, which the platform team has ruled out for this quarter.

**The concept.** AWS WAF associates with CloudFront distributions, Application Load Balancers, API Gateway REST API stages, AppSync GraphQL APIs, Cognito user pools, App Runner services, Verified Access instances and Amplify apps. It cannot be associated with a Network Load Balancer or an EC2 instance.

**Why this is correct.** The NLB is not a WAF resource, so the workload needs a supported layer 7 insertion point in front of it. A CloudFront distribution with the NLB as its origin provides one without touching the load balancer or targets, and its web ACL must be created in the CloudFront (global) scope in us-east-1. Swapping the NLB for an ALB is the tempting near-twin: it works, but it breaks the stated constraint. A Regional web ACL cannot be associated with an NLB at all. Shield Advanced automatic application layer mitigation exists only for CloudFront and ALB protections, relies on a web ACL and has been superseded by the Anti-DDoS managed rule group since March 2026, so it adds nothing for NLB Elastic IPs.

**How to reason it out**

1. Check whether the resource in the path is a supported WAF association target; an NLB is not.
2. Apply the constraint: the load balancer type and targets must stay, which rules out moving to an ALB.
3. Add a supported insertion point in front of the NLB: a CloudFront distribution using the NLB as a custom origin.
4. Create the web ACL in the CloudFront (global) scope in us-east-1 with the managed rule groups and associate it with the distribution.

> **Exam tip:** No WAF on an NLB or instance: add a supported insertion point such as CloudFront in front of it, or change the load balancer to an ALB if that is allowed.

</details>

📖 Learn this topic: [Edge Security on AWS: WAF, Shield, and CloudFront as Controls](https://www.savemycert.com/revision/aws-security-specialty/aws-edge-security-waf-shield-cloudfront/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 8

*Infrastructure Security*

**An e-commerce site serves traffic through a CloudFront distribution in front of an Application Load Balancer. During a recent DDoS attack, the distribution's data transfer charges and the Auto Scaling group behind the ALB both spiked. Finance wants charges like these credited after future attacks, and the team wants DDoS experts available during an event. The company has Enterprise Support. What should the team do?** Choose one.

- **a.** Subscribe to Shield Advanced and protect the distribution, relying on it to cover charges on its ALB origin.
- **b.** Subscribe to Shield Advanced and add both the distribution and the ALB as separate protected resources.
- **c.** Subscribe to Shield Advanced and protect the ALB, relying on Shield Standard at the edge for the distribution.
- **d.** Keep Shield Standard and add the anti-DDoS managed rule group to web ACLs on the distribution and the ALB.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Cost protection follows the protected-resource list. Protecting the distribution does not extend to its origin, so the Auto Scaling charges behind the ALB would not be credited.
- **b** ✅ Each resource whose charges spiked is a protection, so attack-driven charges on either can be claimed under cost protection, and the Shield Response Team is available because the company has Enterprise Support.
- **c** ❌ Shield Standard still mitigates attacks on the distribution, but it gives no cost protection, so the distribution's attack-driven data transfer charges would not be credited.
- **d** ❌ The Anti-DDoS managed rule group mitigates HTTP floods on both resources, but Shield Standard offers no cost protection and no Shield Response Team, so neither requirement is met.

**The concept.** Shield Advanced cost protection credits scaling charges (for example data transfer, Auto Scaling, Route 53 queries) caused by a DDoS attack only on resources that are protected by Shield Advanced. The Shield Response Team (SRT) is available to subscribers with Business or Enterprise Support.

**Why this is correct.** Both the distribution and the ALB incurred attack-driven charges, so both must be Shield Advanced protected resources for cost protection to cover them, and the Enterprise Support plan gives Shield Response Team access. Protecting the distribution does not cover its origin, and leaving the distribution on Shield Standard leaves its data transfer charges uncovered. The Anti-DDoS managed rule group on Shield Standard mitigates floods on both resources but provides neither cost protection nor SRT access.

**How to reason it out**

1. Map the requirements: credits for attack-driven charges and expert help mean Shield Advanced.
2. List every resource whose charges spiked: the distribution and the ALB.
3. Recall that cost protection applies only to protected resources, so add each of them.
4. Confirm the support plan is Business or Enterprise so the SRT can be engaged.

> **Exam tip:** Shield Advanced cost protection follows the protected-resource list: every resource whose charges you want credited must be added as a protection.

</details>

📖 Learn this topic: [Edge Security on AWS: WAF, Shield, and CloudFront as Controls](https://www.savemycert.com/revision/aws-security-specialty/aws-edge-security-waf-shield-cloudfront/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 9

*Infrastructure Security*

**A web application on Amazon EC2 has a server-side request forgery flaw that lets an attacker make it send arbitrary HTTP GET requests. The attacker used it to read the instance role's temporary credentials from the instance metadata service. The application never reads instance metadata itself. Which change MOST directly closes this credential-theft path on the fleet?** Choose one.

- **a.** Add a network ACL outbound rule that denies 169.254.169.254/32 traffic
- **b.** Set the metadata option HttpTokens to required on every instance in the fleet
- **c.** Set the metadata response hop limit to 1 on every instance in the fleet
- **d.** Enable Amazon GuardDuty Runtime Monitoring for every instance in the fleet

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Traffic to the link-local metadata address never leaves the instance and is not filtered by network ACLs or security groups, so the rule has no effect.
- **b** ✅ With HttpTokens required, every metadata read needs a session token that is only issued in response to a PUT request carrying a custom header. A GET-only SSRF primitive cannot obtain the token, so the credential path is closed.
- **c** ❌ The hop limit only governs how far the IMDSv2 token PUT response can travel. The SSRF requests originate on the instance itself, and IMDSv1 GETs ignore the hop limit, so credentials stay readable.
- **d** ❌ Runtime Monitoring and the credential-exfiltration findings detect misuse after the fact; they do not stop the application from fetching the credentials.

**The concept.** IMDSv2 is session-oriented: a client first sends a PUT with the X-aws-ec2-metadata-token-ttl-seconds header to get a token, then presents it on each read. Requiring tokens (HttpTokens=required) turns off the token-less IMDSv1 path.

**Why this is correct.** SSRF flaws usually let an attacker control the URL of a simple GET, not the method or headers. Requiring IMDSv2 removes the one-GET credential path. The hop limit is defence in depth for containers and forwarding hosts, but it does nothing while IMDSv1 is still allowed and the request comes from the host. Network ACLs and security groups do not filter link-local metadata traffic. GuardDuty detects credential use from outside AWS but prevents nothing.

**How to reason it out**

1. Identify the attack primitive: attacker-controlled GET requests from the instance.
2. Ask which control makes a GET alone insufficient to read metadata.
3. Recall that IMDSv2 requires a token obtained through a custom-header PUT.
4. Rule out controls that do not apply to link-local traffic or that only detect.

> **Exam tip:** SSRF credential theft from EC2 is closed by requiring IMDSv2 tokens; hop limits, network filters and detectors are not substitutes.

</details>

📖 Learn this topic: [Securing Compute Workloads: EC2, Containers, and Lambda](https://www.savemycert.com/revision/aws-security-specialty/aws-compute-workload-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 10

*Infrastructure Security*

**To add a subnet-level egress control, a team attaches a custom network ACL to a private subnet; the instances' security group is unchanged. The ACL allows outbound TCP 443 to 0.0.0.0/0 and inbound TCP 22 from the bastion subnet only. Package downloads over HTTPS from the subnet's instances now time out. Which change restores them?** Choose one.

- **a.** Add an outbound ACL allow for TCP 1024-65535 to 0.0.0.0/0 for the replies.
- **b.** Add an inbound ACL allow for TCP 1024-65535 from 0.0.0.0/0 for the replies.
- **c.** Add an inbound security group allow for TCP 443 from 0.0.0.0/0 for the replies.
- **d.** Add an inbound ACL allow for TCP 443 from 0.0.0.0/0 for the replies.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Wrong direction. The instance initiated the connection, so the replies arrive inbound; outbound ephemeral rules are what a server subnet needs for its responses.
- **b** ✅ The ACL is stateless: the repository replies from port 443 to the instance's ephemeral port, so the inbound direction needs an allow for the ephemeral destination range.
- **c** ❌ Security groups are stateful, so replies to an allowed outbound connection are already permitted; the drop is happening at the stateless ACL.
- **d** ❌ ACL rules match the destination port. The reply's destination is the client's ephemeral port, not 443, so an inbound 443 rule never matches it.

**The concept.** Security groups are stateful (replies to an allowed connection are tracked and permitted automatically); network ACLs are stateless, so each direction needs its own rule and rules match on the destination port.

**Why this is correct.** The instances start the connection, so the request leaves on destination port 443 and the reply comes back inbound to the instance's ephemeral port. The security group still permits that reply implicitly because it tracks connections. The ACL does not, and its inbound rules only allow SSH, so the reply is dropped. The fix is an inbound allow for the ephemeral range. An inbound 443 rule is tempting but matches the wrong port; an outbound ephemeral rule is the fix for the opposite case, where the subnet hosts a server.

**How to reason it out**

1. Identify who initiates the connection: here the instance is the client.
2. Trace the reply: source port 443, destination the client's ephemeral port, arriving inbound.
3. Remember ACL rules match destination ports and are evaluated per direction.
4. Add the inbound ephemeral-range allow; nothing changes on the stateful security group.

> **Exam tip:** Stateless ACL: the reply needs a rule in the opposite direction, on the ephemeral destination port of whoever started the connection.

</details>

📖 Learn this topic: [Network Security Controls: SGs, NACLs, Network Firewall, and Egress](https://www.savemycert.com/revision/aws-security-specialty/aws-network-security-controls/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 11

*Identity and Access Management*

**A security engineer enforces MFA with an identity policy statement that denies all actions under the condition "Bool": { "aws:MultiFactorAuthPresent": "false" }. Console users who have not enrolled a device are blocked as intended, but a nightly job that signs requests with an IAM user's long-term access keys still calls every API without error. What is the cause, and what change closes the gap?** Choose one.

- **a.** The key is missing from access-key requests, so Bool never matches; switch the deny to BoolIfExists.
- **b.** The key is present and true for access-key requests; keep Bool but compare it against "true" in the deny.
- **c.** The key covers console sign-in alone; test aws:MultiFactorAuthAge with NumericGreaterThan in the deny.
- **d.** The key is missing from access-key requests; add a Null condition on the key with the value "false".

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ aws:MultiFactorAuthPresent is added to the request context only for temporary credentials. With the key absent, a plain Bool condition cannot match and the deny is skipped. BoolIfExists treats a missing key as a match, so the deny now also applies to access-key callers.
- **b** ❌ Long-term access-key requests do not carry the key at all, so it is not "present and true". Comparing against "true" would deny every MFA-authenticated session instead of the access-key traffic.
- **c** ❌ aws:MultiFactorAuthAge is also absent from long-term access-key requests, so a numeric condition on it does not match them either. It limits how long ago MFA happened for sessions that have MFA.
- **d** ❌ Null with "false" matches only when the key is present, so it still skips access-key requests where the key is absent. Null with "true" would target them; "false" inverts the intent.

**The concept.** aws:MultiFactorAuthPresent is in the request context only when the call uses temporary credentials. Requests signed with long-term access keys omit it, and a condition operator without IfExists does not match a missing key.

**Why this is correct.** The symptom is a deny that blocks console users (key present, value false) but not access keys (key absent). A plain Bool comparison needs the key to exist, so access-key traffic slips through. BoolIfExists evaluates to true when the key is missing, extending the deny to callers that cannot carry MFA. Comparing against "true" flips the policy onto MFA users; a Null condition with "false" is the opposite test (key present); aws:MultiFactorAuthAge is absent in exactly the same requests.

**How to reason it out**

1. Note which callers are blocked (console sessions) and which are not (long-term access keys).
2. Recall that aws:MultiFactorAuthPresent is only populated for temporary credentials.
3. Recall that a condition on a missing key does not match unless the operator uses IfExists (or a Null test for "true").
4. Choose BoolIfExists so the deny treats an absent key as "no MFA".

> **Exam tip:** An MFA deny must use BoolIfExists on aws:MultiFactorAuthPresent; plain Bool silently exempts long-term access keys.

</details>

📖 Learn this topic: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 12

*Identity and Access Management*

**A company attaches a policy to every IAM user that denies all actions when aws:MultiFactorAuthPresent is false (BoolIfExists). Existing users with devices work normally, but newly created users who sign in to the console with only a password cannot register their first MFA device, because the enrollment calls are denied too. Which change lets them enroll while leaving MFA required for everything else?** Choose one.

- **a.** Change the deny's operator from BoolIfExists to Bool so console sessions signed in with a password stop matching.
- **b.** Move the deny into a permissions boundary on new users so the enrollment actions sit outside it.
- **c.** Write the deny with NotAction that lists the enrollment actions, such as iam:EnableMFADevice.
- **d.** Add a separate Allow statement for the MFA enrollment actions and leave the deny statement as it is.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A password-only console session carries aws:MultiFactorAuthPresent with the value false, so Bool still matches and still denies. The change would also exempt long-term access-key requests.
- **b** ❌ A deny in a permissions boundary still denies; a boundary only limits the maximum permissions and cannot carve out exceptions from its own deny statement.
- **c** ✅ With NotAction, the deny applies to everything except the listed self-service actions (create, enable, resync and list MFA devices, plus reading the user's own details), so a user without MFA can enroll a device while every other action still requires MFA.
- **d** ❌ An explicit deny overrides any allow, so a separate Allow statement for the enrollment actions does not get past the existing deny.

**The concept.** An MFA-enforcement deny must exempt the self-service actions a user needs to enroll a device; this is done inside the deny statement with NotAction, because an explicit deny cannot be overridden by an allow.

**Why this is correct.** The enrollment calls fail because the deny matches them. The fix is to stop the deny from covering them: NotAction lists the MFA self-service actions (such as iam:CreateVirtualMFADevice, iam:EnableMFADevice, iam:ResyncMFADevice, iam:ListMFADevices) and iam:GetUser, and the deny applies to everything else. A separate Allow loses to the explicit deny. Switching to Bool does not help console users, whose sessions carry the key with the value false. Moving the deny into a permissions boundary keeps it a deny.

**How to reason it out**

1. Recognize that the enrollment calls are blocked by an explicit deny.
2. Recall that an explicit deny beats every allow, so adding an Allow cannot help.
3. Exclude the enrollment actions from the deny itself with NotAction.
4. Keep BoolIfExists so long-term access-key requests stay denied.

> **Exam tip:** To let users bootstrap MFA, carve the enrollment actions out of the deny with NotAction; never try to override a deny with an allow.

</details>

📖 Learn this topic: [AWS Authentication Strategies: MFA, STS, and Federation](https://www.savemycert.com/revision/aws-security-specialty/aws-authentication-strategies-iam-federation/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 13

*Identity and Access Management*

**A security engineer is documenting how AWS authorizes a request from a role in a member account when an identity policy, a same-account bucket policy, an SCP, a permissions boundary and a session policy all apply to it. Which statement about the evaluation is accurate?** Choose one.

- **a.** A bucket policy Allow naming the role ends the evaluation early, even when the SCPs on the account's OU path do not allow it.
- **b.** A permissions boundary Allow supplies the grant in evaluation when neither the identity policy nor the bucket policy names the action.
- **c.** An identity policy Allow is final once matched, so a Deny statement in the bucket policy cannot block the role's session request.
- **d.** An explicit Deny in any of the five policies ends evaluation, and an Allow in a ceiling such as the SCP grants nothing alone.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ SCPs limit every principal in a member account, whichever policy grants the action. If no SCP on the path allows it, the request is denied despite the bucket policy.
- **b** ❌ A boundary sets the maximum an identity can have and never grants by itself. With no Allow in the identity or bucket policy, the request is implicitly denied.
- **c** ❌ Evaluation does not stop at an identity-policy Allow. An explicit Deny in the bucket policy, or in any other applicable policy, overrides it.
- **d** ✅ Both halves are true: an explicit Deny anywhere wins, and SCPs, permissions boundaries and session policies are filters that set a maximum. Only identity- and resource-based policies grant.

**The concept.** AWS evaluates every applicable policy: an explicit Deny ends evaluation; the request must be allowed by every SCP/RCP on the path, granted by an identity- or resource-based policy, and fall within any permissions boundary and session policy. Anything not allowed is implicitly denied.

**Why this is correct.** The accurate statement combines the two rules that most often trip people up. A Deny in any policy type ends evaluation, and the ceiling types (SCP, RCP, permissions boundary, session policy) only filter: an Allow in them is necessary when they apply but never sufficient. A bucket policy grant does not bypass SCPs in a member account; an identity-policy Allow does not shield a request from a Deny elsewhere; and a boundary cannot stand in for a missing grant.

**How to reason it out**

1. Look for an explicit Deny in every applicable policy; one match ends evaluation.
2. Check that the SCPs (and RCPs for the resource) on the path allow the action.
3. Confirm that an identity- or resource-based policy actually grants it.
4. Confirm the action also falls within the permissions boundary and the session policy.

> **Exam tip:** Deny anywhere wins; SCPs, RCPs, boundaries and session policies only filter; only identity and resource policies grant.

</details>

📖 Learn this topic: [IAM Policy Evaluation and Authorization Strategies on AWS](https://www.savemycert.com/revision/aws-security-specialty/aws-iam-policy-evaluation-authorization/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 14

*Identity and Access Management*

**A large enterprise runs more than 200 accounts in AWS Organizations. The security team is spending significant effort tracking a separate root user password and MFA device for every member account, and worries these credentials are an unmanaged attack surface. They still need a way to perform the rare root-only tasks. Which approach best addresses this?** Choose one.

- **a.** Store each member account's root credentials in AWS Secrets Manager and rotate them automatically on a schedule.
- **b.** Attach an SCP that denies all actions to the root user in every member account, eliminating the need to manage root credentials.
- **c.** Enable centralized root access management in AWS Organizations to remove root user credentials from member accounts, and perform the remaining root-only tasks through short-lived, task-scoped privileged root sessions from the management or a delegated administrator account.
- **d.** Configure IAM Identity Center permission sets to replace each member account's root user with a federated administrator.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Rotating and vaulting root credentials still leaves them existing and reachable; it manages the surface rather than removing it, which is exactly the pain the team wants to eliminate.
- **b** ❌ An SCP that denies everything to root would block even the legitimate root-only tasks (like recovering from a resource policy lockout) and does not remove or centralize the credentials, which still exist and must be secured.
- **c** ✅ Centralized root access management deletes long-term root credentials from member accounts entirely — a credential that does not exist cannot be phished — while still allowing the handful of genuine root-only tasks via short-lived privileged sessions initiated centrally.
- **d** ❌ Permission sets provision IAM roles for workforce access; they neither remove the root user nor perform root-only tasks, which no IAM role can do. Root and Identity Center solve different problems.

**The concept.** Centralized root access management is an AWS Organizations feature that removes root credentials from member accounts and lets an authorized central account perform residual root-only tasks via short-lived privileged sessions.

**Why this is correct.** Removing member-account root credentials shrinks the attack surface to nothing for those accounts while preserving a path to the rare root-only operations. A deny-all SCP (a) would also block the legitimate root tasks and leaves the credentials in place. Identity Center (b) cannot perform root-only actions. Vaulting and rotating (d) still leaves live root credentials to defend.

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

**Auditors require that no object in an S3 bucket can be read or written over plain HTTP, regardless of what identity-based policies grant the caller. A security engineer will add one statement to the bucket policy with Principal "*", Action "s3:*", and the bucket and object ARNs as resources. Which Effect and Condition meet the requirement?** Choose one.

- **a.** "Effect": "Allow" with "Condition": {"Bool": {"aws:SecureTransport": "true"}}
- **b.** "Effect": "Allow" with "Condition": {"NumericGreaterThanEquals": {"s3:TlsVersion": "1.2"}}
- **c.** "Effect": "Deny" with "Condition": {"NumericLessThan": {"s3:TlsVersion": "1.2"}}
- **d.** "Effect": "Deny" with "Condition": {"Bool": {"aws:SecureTransport": "false"}}

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An Allow only adds permission. Callers whose identity policies already allow S3 actions can still use HTTP, because nothing denies them. Enforcement that overrides other policies needs an explicit Deny.
- **b** ❌ An Allow only adds permission for TLS 1.2+ requests. It denies nothing, so a caller whose identity policy already allows S3 actions can still read and write over plain HTTP.
- **c** ❌ Plain HTTP requests carry no TLS version, so the s3:TlsVersion key is absent from the request context. A condition operator without IfExists does not match a missing key, so the deny never applies to HTTP and plaintext access stays open. This statement is a useful addition for raising the minimum version, not a replacement for the transport check.
- **d** ✅ aws:SecureTransport is false for a request sent over HTTP, so this statement denies every plaintext request. An explicit deny overrides any allow in identity or bucket policies, which meets "regardless of what identity-based policies grant".

**The concept.** S3 enforces encrypted transport through a bucket policy that explicitly denies requests where aws:SecureTransport is false. An explicit deny overrides every allow, so the control holds whatever the caller's IAM permissions are.

**Why this is correct.** For an HTTP request, aws:SecureTransport evaluates to false, so a Deny conditioned on that value blocks all plaintext access and wins over any allow. Both Allow statements fail for the same reason: allows elsewhere still grant HTTP access, and an Allow cannot take that away. The s3:TlsVersion deny is the subtle trap: the key exists only for TLS requests, so on an HTTP request it is missing, the NumericLessThan condition does not match, and the deny is skipped. Use s3:TlsVersion in addition to the SecureTransport deny when a minimum version is also required.

**How to reason it out**

1. The requirement must hold regardless of other policies, so the statement must be an explicit Deny.
2. For HTTP requests, aws:SecureTransport is false, so the Deny must match the value "false".
3. Check what each condition key looks like on a plaintext request: s3:TlsVersion is absent, so a condition on it alone does not match.
4. Choose the Deny on aws:SecureTransport false; add a version deny only as a second statement.

> **Exam tip:** Enforce TLS on S3 with Deny + aws:SecureTransport false; s3:TlsVersion only raises the version for requests that already use TLS.

</details>

📖 Learn this topic: [Data in Transit on AWS: TLS, ACM, and End-to-End Encryption Design](https://www.savemycert.com/revision/aws-security-specialty/aws-data-in-transit-tls-acm/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 16

*Data Protection*

**A public website served through an Application Load Balancer used a certificate that AWS Certificate Manager (ACM) issued with DNS validation. Renewal has worked automatically for two years. After the team migrated the domain to a new hosted zone, the certificate expired and users now see trust errors. What is the root cause?** Choose one.

- **a.** ACM certificates have a hard two-year maximum lifetime and must be manually re-requested once that period elapses.
- **b.** The DNS validation CNAME record was not carried over to the new hosted zone, so ACM could no longer re-validate the domain and managed renewal silently failed.
- **c.** The ALB stopped presenting the certificate because moving the zone detached it from the listener, so the browser fell back to an expired cached copy.
- **d.** Moving the domain to a new hosted zone changed the certificate to email validation, which requires an approver to click a link at each renewal.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ There is no two-year cap that forces manual re-request. ACM renews public certificates automatically as long as they remain in use and can still be validated, so the coincidental two-year mark is a distractor, not the cause.
- **b** ✅ ACM managed renewal re-checks the validation CNAME on every renewal. If the record is missing after a zone migration, ACM cannot re-validate ownership and renewal fails without any manual action to alert the team. Restoring the identical CNAME lets managed renewal proceed.
- **c** ❌ A hosted-zone migration does not detach a certificate from an ALB listener, and browsers do not serve an expired certificate from cache. The observable expiry points squarely at a failed renewal caused by the missing validation record.
- **d** ❌ Changing a hosted zone does not convert a DNS-validated certificate to email validation. The validation method is fixed when the certificate is requested; the failure is the absent CNAME, not a method switch.

**The concept.** ACM managed renewal for DNS-validated public certificates depends on the validation CNAME remaining published; deleting or failing to migrate it breaks automatic renewal.

**Why this is correct.** Managed renewal re-validates domain ownership by re-reading the CNAME ACM created. A zone migration that omits the record removes ACM's ability to validate, so the certificate expires with no manual event to flag it — the classic silent outage. Option a invents a lifetime cap. Option d wrongly claims the validation method changed. Option c misdescribes both ALB behaviour and browser caching.

**How to reason it out**

1. Confirm the certificate is ACM-issued and DNS-validated, not imported.
2. Check the current hosted zone for the ACM validation CNAME record.
3. Republish the exact CNAME record ACM created so ownership can be re-validated.
4. Add the DaysToExpiry CloudWatch metric or the acm-certificate-expiration-check Config rule to catch future renewal failures early.

> **Exam tip:** DNS-validated ACM certificates auto-renew only while the validation CNAME stays published — a zone migration that drops the record causes a silent expiry.

</details>

📖 Learn this topic: [Data in Transit on AWS: TLS, ACM, and End-to-End Encryption Design](https://www.savemycert.com/revision/aws-security-specialty/aws-data-in-transit-tls-acm/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 17

*Data Protection*

**A security team is choosing the KMS key for a new S3 bucket that holds payroll exports. They need to edit who may use the key, set a 180-day rotation period, and cut off S3's access to the data by disabling the key during an incident. They do not want to store or back up key material themselves. Which key meets these requirements?** Choose one.

- **a.** A customer managed key whose key material is generated by AWS KMS
- **b.** The AWS managed key aws/s3, with S3 Bucket Keys enabled on the bucket
- **c.** An AWS owned key, which is what SSE-S3 default encryption uses
- **d.** A customer managed key created with key material imported from on premises

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A customer managed key has an editable key policy, supports automatic rotation with a custom period (90-2,560 days) and can be disabled to stop S3 from decrypting. KMS-generated material is stored and kept durable by AWS, so the team holds no key material.
- **b** ❌ You can view the aws/s3 key and its use is logged, but you cannot edit its key policy, change its yearly rotation, or disable it. Bucket Keys only reduce KMS request volume.
- **c** ❌ AWS owned keys sit in AWS accounts. You cannot see, edit, rotate on your own schedule, or disable them, so none of the three control requirements can be met.
- **d** ❌ Imported key material gives the policy and disable controls, but it cannot use automatic rotation with a period (it rotates on demand after you import new material), and the team must keep a durable copy of the material, which they do not want.

**The concept.** Only customer managed keys give an editable key policy, a rotation schedule you set, and the ability to disable the key. Where the key material comes from decides who keeps it durable: KMS-generated material is AWS's job, imported material is yours.

**Why this is correct.** Three of the requirements (edit the policy, set the rotation period, disable the key) rule out AWS managed and AWS owned keys. The remaining choice is the key material origin. Imported material breaks two requirements: automatic rotation with a custom period is not available for it, and the customer must keep a copy of the material to re-import if it expires or is deleted. KMS-generated material in a customer managed key meets every requirement.

**How to reason it out**

1. List the controls the team needs: policy edits, a custom rotation period, the ability to disable.
2. Remove AWS owned and AWS managed keys, which offer none of these controls.
3. Compare KMS-generated and imported material against the custody and rotation constraints.
4. Choose a customer managed key with KMS-generated material.

> **Exam tip:** Editable policy + your rotation schedule + disable = customer managed key; add "no key material to look after" and it must be KMS-generated, not imported.

</details>

📖 Learn this topic: [Encryption at Rest on AWS: KMS Keys, Key Policies, and Service Integration](https://www.savemycert.com/revision/aws-security-specialty/aws-encryption-at-rest-kms/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 18

*Data Protection*

**A team stores an Amazon RDS for PostgreSQL database password in Parameter Store as a SecureString. A new requirement says the password must change automatically every 30 days, and the team does not want to write or maintain rotation code. Which change meets the requirement with the least operational effort?** Choose one.

- **a.** Keep the password in Parameter Store and attach an advanced-tier parameter policy with a 30-day Expiration action.
- **b.** Move the password into Secrets Manager and have an EventBridge rule run a custom Lambda that calls PutSecretValue on a 30-day schedule.
- **c.** Move the password into Secrets Manager under a customer managed key and rotate that KMS key on demand on a 30-day schedule.
- **d.** Move the password into Secrets Manager and turn on 30-day rotation using the AWS-provided RDS rotation template.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Parameter policies (advanced tier) can expire a parameter or send notifications before and after expiry, but they never generate a new password or apply it to the database.
- **b** ❌ The secret would change on schedule, but the team must write and maintain the Lambda that generates the password, applies it to the database and stores it - exactly the code the requirement rules out.
- **c** ❌ Rotating the KMS key changes the key material that encrypts the secret. The stored value, and the password the database accepts, stay the same.
- **d** ✅ Secrets Manager has built-in rotation. For RDS it deploys a rotation function from an AWS-provided template that you configure rather than write, so a 30-day schedule meets the mandate without custom code.

**The concept.** Parameter Store SecureString encrypts a value but has no rotation engine. Secrets Manager rotates secrets on a schedule, and for Amazon RDS it supplies the rotation logic as an AWS-provided template (or, for an RDS-managed master user password, rotates it with no function in your account at all).

**Why this is correct.** The deciding constraint is automatic rotation without writing code. Secrets Manager rotates a credential natively, and for RDS the rotation function comes from an AWS template you configure rather than write. The parameter-policy option confuses expiration notices with rotation. Moving to Secrets Manager but scheduling your own Lambda achieves rotation while making the team own the code. Rotating the KMS key re-keys the encryption, not the password.

**How to reason it out**

1. Separate "rotate the credential" from "rotate the key that encrypts it" - the requirement is about the password.
2. Recall that Parameter Store has no native rotation; its parameter policies only expire or notify.
3. Choose Secrets Manager, whose rotation for RDS uses an AWS-provided template instead of custom code.
4. Set the rotation schedule on the secret to 30 days.

> **Exam tip:** A credential that must rotate automatically belongs in Secrets Manager; Parameter Store only stores and encrypts it.

</details>

📖 Learn this topic: [Protecting Secrets, Confidential Data, and Cryptographic Key Material](https://www.savemycert.com/revision/aws-security-specialty/aws-secrets-keys-confidential-data/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 19

*Security Foundations and Governance*

**A company runs development and production in one AWS account, separated by VPCs. An attacker used a developer's leaked access keys to read production data. The security architect must contain a future compromise of the development environment, even if a developer later grants themselves broad IAM permissions inside that environment. Which design meets this requirement?** Choose one.

- **a.** Move development and production into separate accounts in different OUs, with SCP guardrails on each OU.
- **b.** Keep one account, split development and production into separate VPCs, and add permissions boundaries to development roles.
- **c.** Move to separate accounts, but have both accounts trust one shared administrator role in the development account.
- **d.** Keep one account and scope development roles to development resources with ABAC conditions on environment tags.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Account boundaries hold even when IAM inside the development account is loosened: production resources stay unreachable unless the production side explicitly grants cross-account access, and OU-level SCPs cap what the development account can do.
- **b** ❌ Both controls live inside the shared account. A developer who can administer IAM there can remove or widen the boundary, and VPCs do not separate IAM-authorized API access to production data.
- **c** ❌ The separate accounts are undone by the shared trust: a compromise of the development account can assume the role that production trusts, which recreates the single blast radius.
- **d** ❌ Tag-based conditions are written into IAM policies in the same account, so the self-granted broad permissions the stem anticipates would bypass them.

**The concept.** An AWS account is the strongest isolation boundary AWS offers: access across accounts needs an explicit grant on the side that owns the resource, and organization policies attach per account and OU.

**Why this is correct.** The requirement is to contain a compromise even when IAM inside the development environment is changed. Separate accounts do that, because production data in another account is reachable only through explicit cross-account grants that production controls, and SCPs on the OUs cap what the development account can do. VPC separation, permissions boundaries and ABAC are in-account controls that an IAM administrator in the same account can alter. A shared administrator role trusted by both accounts rebuilds the bridge the account split was meant to remove.

**How to reason it out**

1. Find the threat: someone inside the development environment who can change IAM there.
2. Discard controls that live inside the same account, because that person can change them.
3. Prefer an account boundary, where the production side must explicitly grant access.
4. Check that no shared trust relationship reconnects the two accounts.

> **Exam tip:** Isolate environments with separate accounts; in-account controls fail when the account itself is compromised.

</details>

📖 Learn this topic: [AWS Organizations, SCPs, and Control Tower: Multi-Account Security Strategy](https://www.savemycert.com/revision/aws-security-specialty/aws-organizations-multi-account-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

## Question 20

*Security Foundations and Governance*

**A security team finds that the baseline security groups and IAM roles in 40 member accounts were set up by hand and no longer match. Leadership now requires that every change to this baseline is peer reviewed, attributable to an author, and revertible to the last approved version. Which approach meets these requirements?** Choose one.

- **a.** Deploy an AWS Config conformance pack that reports security groups and roles differing from the baseline.
- **b.** Keep the baseline templates in a versioned S3 bucket, and deploy each new object version with StackSets.
- **c.** Use Firewall Manager security group policies to audit the groups and remediate groups that drift from a reference group.
- **d.** Keep the baseline templates in a Git repository, merge changes by pull request, and deploy them with StackSets.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A conformance pack evaluates and reports resources after they exist. It detects differences but gives no review step before a change and no approved version to revert to.
- **b** ❌ S3 Versioning keeps earlier template versions so a revert is possible, but nothing reviews a change before it is uploaded and the object version does not record who wrote it.
- **c** ❌ Firewall Manager can enforce security groups, but it does not manage IAM roles, and its policies do not provide a peer-reviewed, versioned change history for the baseline.
- **d** ✅ The repository gives peer review (pull requests), authorship and history (commits), and a known-good version to roll back to; StackSets push the same reviewed template to every account.

**The concept.** Infrastructure as code turns the security baseline into a versioned artifact: the template, not the console, is where controls are defined, reviewed and rolled back.

**Why this is correct.** The requirement has three parts: review before change, attribution, and revert to an approved version. Only a source-controlled template workflow supplies all three, and deploying it with StackSets keeps all 40 accounts identical. A versioned S3 bucket gives revert but no review step and no record of the author of each change. A Config conformance pack is detective — it reports drift after the fact. Firewall Manager security group policies cover security groups only, not IAM roles, and do not version the baseline.

**How to reason it out**

1. List the requirements: peer review, authorship, revert to approved version, and coverage of both security groups and roles.
2. Rule out detective tools that only report differences after deployment.
3. Rule out storage that keeps versions but has no review step or authorship record.
4. Choose templates in source control, merged by pull request and deployed with StackSets.

> **Exam tip:** Consistency plus change control comes from templates in source control with reviewed merges; detective tools report drift but do not govern change.

</details>

📖 Learn this topic: [Secure IaC Deployment: CloudFormation, StackSets, and Service Catalog](https://www.savemycert.com/revision/aws-security-specialty/aws-secure-deployment-strategy-iac/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

---

[← Back to the SCS-C03 study guide](README.md)
