# Domain 2: Incident Response (14%)

Incident Response covers building and rehearsing the response plan before anything happens, then running containment, forensics, and recovery on a live event without destroying evidence. Most questions test sequencing: which step comes first, and which action is reversible.

## 2.1 Design and test an incident response plan

- **Lifecycle:** the AWS Security Incident Response Guide uses four NIST-aligned phases: prepare, detect and analyze, contain/eradicate/recover, then post-incident review. This task weighs preparation and testing most heavily.
- **What the cloud changes:**
  - All control-plane activity goes through APIs that CloudTrail records, so most attacker steps can be rebuilt from logs.
  - Elasticity lets you isolate and snapshot instead of powering off, so evidence and recovery stop competing.
  - Credential compromise is at least as likely as host compromise.

| Phase                              | What to have ready                                                                                                             |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Preparation                        | IR roles in every account, break-glass path, forensics account, runbooks, security contacts, tags, Shield Advanced protections |
| Detection and analysis             | GuardDuty, Security Hub, CloudTrail (org trail), Detective, Athena                                                             |
| Containment, eradication, recovery | Isolation security groups, key deactivation, session revocation, clean AMIs, backups, Application Recovery Controller          |
| Post-incident                      | Root cause, lessons learned, control and playbook updates                                                                      |

- **Access before the incident:** a scoped IR role in each account, assumed cross-account from the security or forensics account. It needs broad read access plus containment actions such as editing security groups, deactivating keys, taking snapshots, and tagging. Granting access mid-incident is slow and may be impossible if IAM itself is compromised.
- **Break-glass:** MFA-protected elevated access with credentials stored out of band, and an alert on every use. It exists for when federation is down or untrusted.
- **Be reachable:** register the **security alternate contact** on every account. AWS Health events (such as exposed keys) and Trust & Safety abuse notices are compromise signals and must reach responders.
- **Tags are IR infrastructure:** owner, environment, and data classification tell a responder who to call and how big the blast radius is.
- **Credential decisions:**

| Credential                    | Contain with                                                   | Why not the alternative                                                                      |
| ----------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| IAM user access key           | **Deactivate** first                                           | Deleting is irreversible and loses the key ID you pivot on; delete during eradication        |
| Role or other STS credentials | Inline deny on `*` with `DateLessThan` on `aws:TokenIssueTime` | STS credentials cannot be recalled; deleting the role breaks workloads and destroys evidence |

- The IAM console's **Revoke active sessions** button attaches exactly that deny (the `AWSRevokeOlderSessions` policy). Legitimate callers recover by fetching new credentials.
- **Forensics account:** an isolated member account that holds pre-built analysis AMIs, an evidence bucket, and a rehearsed snapshot-sharing workflow. The attacker's credentials cannot reach it.
- **Automated Forensics Orchestrator for Amazon EC2:** an AWS solution built on Step Functions and Lambda. It captures disk and memory, isolates the instance, and stages the evidence in the forensics account.
- **Blast radius:** separate accounts for workloads, log archive, security tooling, and forensics. Put immutable central logs out of the attacker's reach. Shield Advanced protections, health checks, and escalation paths must be associated before a DDoS starts.
- **Runbooks as code:**
  - Systems Manager Automation documents are versioned, IAM-scoped, logged, and repeatable.
  - OpsCenter attaches runbooks to each OpsItem.
  - SageMaker AI notebooks capture exploratory analysis as steps you can re-run.
  - Step Functions orchestrates multi-step response with retries and branches.
- **Human approval:** reversible, low-risk actions can run fully automatically. High-impact actions, such as isolating production or revoking a widely used role, wait at an approval step (for example `aws:approve`).
- **Testing ladder:**
  - Tabletop exercise: talk through the playbook with no infrastructure touched.
  - Game day: run the plan against a simulated incident.
  - GuardDuty sample findings: prove the finding reaches Security Hub, EventBridge, the responder, and on-call.
  - Fault Injection Service: controlled, stop-condition-guarded faults.
  - Resilience Hub: check that RTO and RPO targets are achievable.
  - Every test ends with measured times and playbook updates.
- **Analysis is a preparation decision:** CloudTrail data events, Detective history, and Security Hub are useful only if switched on ahead of time. "Which objects were read?" has no answer without data events.

📖 Full lesson: [Design and Test an AWS Incident Response Plan (SCS-C03)](https://www.savemycert.com/revision/aws-security-specialty/aws-incident-response-plan/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 2.2 Respond to security events

- **Validate first.** A finding is a claim. Check that the resource exists and who owns it (tags), read the finding details, and pivot into Detective or CloudTrail to see whether it is part of something bigger. Isolating a host while the attacker still holds its role credentials achieves nothing.
- **Keep the stages apart:**
  - Containment stops spread and keeps evidence.
  - Eradication removes the threat.
  - Recovery restores from known-good sources.
  - Never eradicate before capture, and never recover from unverified artifacts.

| Scenario           | Contain                                                                 | Preserve first                             | Eradicate / recover                                        |
| ------------------ | ----------------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------- |
| Compromised EC2    | Isolation SG, detach from ASG and target groups, termination protection | EBS snapshots, memory, metadata, logs      | Terminate after capture; rebuild from a clean, patched AMI |
| Leaked credentials | Deactivate keys; `aws:TokenIssueTime` deny for sessions                 | CloudTrail history for the credential      | Rotate, remove persistence, delete keys                    |
| Public S3 bucket   | Block Public Access; correct the bucket policy and ACLs                 | Server access logs, CloudTrail data events | Rotate exposed secrets, tighten preventive controls        |

- **EC2 isolation traps:**
  - An isolation security group with no inbound or outbound rules is the standard per-instance move.
  - Security groups track connections, so an attacker's **established session can survive** the swap.
  - A NACL deny is stateless and cuts live sessions immediately, but it affects the whole subnet.
  - Detach the instance from its Auto Scaling group first. Auto Scaling can terminate it despite termination protection.
- **Order of volatility:** snapshot every EBS volume before touching the box, and capture memory while it is still running. Stopping the instance loses RAM and instance-store data.
- **Kill the identity too:** instance profile credentials may already be stolen (the `InstanceCredentialExfiltration.OutsideAWS` finding). Revoke the role's sessions.
- **Leaked access keys:** AWS may raise a Health event and attach a quarantine managed policy. Treat that as a trigger for your own playbook, not as the fix.
- **Hunt for persistence:** search CloudTrail for `CreateUser`, `CreateAccessKey`, `CreateLoginProfile`, `CreateRole`, `AttachRolePolicy`, `PutUserPolicy`, and `UpdateAssumeRolePolicy`. Then rotate every secret the credential could reach.
- **S3 exposure:**
  - Block Public Access overrides policy and ACL grants in one step, and account-level BPA overrides bucket settings.
  - Afterwards, look for attacker-added cross-account principals.
  - CloudTrail data events show caller and IP but only if enabled beforehand. Server access logs are best effort but include anonymous requests.
  - If neither was on, assume the whole bucket was exposed.
- **Evidence handling:**
  - Share snapshots to the forensics account through create-volume permissions, then copy them there so the source cannot delete them. Attach the volumes to an analysis instance as non-boot devices.
  - Snapshots encrypted with **aws/ebs cannot be shared**. They need a customer managed key that grants the forensics account, or a re-encrypting copy.
  - Chain of custody: record who, when, and from where; hash the images; work on copies.
- **Scoping tools:** Detective's behavior graph for blast radius and root cause; Athena over the CloudTrail archive for a minute-by-minute timeline filtered by key ID, session name, or IP.
- **Automated containment:**
  - GuardDuty finding, then EventBridge rule on type and severity, then Lambda for API actions or an SSM Automation runbook for instance procedures.
  - Security Hub **custom actions** give analysts a manual trigger into the same responders.
  - Responders use their own scoped roles and log every action.
- **Working with AWS:** report abuse coming from someone else's AWS resources through the abuse channel. For incidents in your own account, open a Support case. AWS will not investigate inside your workloads for you (shared responsibility).
- **Post-incident:** trace the causal chain (for example an unpatched service, an open security group, and an over-broad role). Then patch, tighten, add the missing detection, and fix the runbook. Answers that close the loop beat answers that only restore service.

📖 Full lesson: [Responding to AWS Security Events: Compromised EC2, Credentials, and S3](https://www.savemycert.com/revision/aws-security-specialty/aws-security-incident-response/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
