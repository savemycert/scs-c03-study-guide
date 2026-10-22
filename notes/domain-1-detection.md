# Domain 1: Detection (16%)

Detection covers turning on the right detective services across an organization, collecting and protecting the logs they rely on, and fixing a pipeline when a signal stops arriving. Questions usually hinge on picking the one service built for the need, or on the exact permission or setting that broke.

## 1.1 Design and implement monitoring and alerting solutions for an AWS account or organization

- **Start from the workload, not the service list.** Identify the services in the data path, the identities that can touch it, the data classification, and the compliance regime. Each fact implies a signal: API activity, network telemetry, data-access monitoring, or configuration assessment.
- **Availability is a security signal.** Failing Route 53 health checks, a target group with zero healthy targets, or a spike in 5XX errors can be the first sign of a DoS or cryptomining. An alarm on missing data catches an agent that quietly stopped reporting.
- A good design names an owner for every alert. "Collects more data" loses to "the alert reaches someone who acts".

| Need in the stem                                                        | Service              |
| ----------------------------------------------------------------------- | -------------------- |
| Malicious or unauthorized activity (credential theft, C2, cryptomining) | Amazon GuardDuty     |
| PII or credentials sitting in S3                                        | Amazon Macie         |
| CVEs or unintended network exposure on EC2, ECR images, Lambda          | Amazon Inspector     |
| Misconfiguration and compliance against rules, change history           | AWS Config           |
| One view of all findings across accounts and Regions                    | AWS Security Hub     |
| Normalize and retain raw security data, feed a SIEM                     | Amazon Security Lake |
| Root cause and entity history behind a finding                          | Amazon Detective     |

- **Threat vs vulnerability:** GuardDuty reports someone acting badly; Inspector reports a weakness nobody has used yet. Macie is the only one that reads your data.
- **Delegated administrator pattern:** the management account nominates a security tooling member account to run GuardDuty, Security Hub, Macie, Inspector, and Config for the whole organization. Running daily security operations from the management account is the distractor.
- **Security Hub has two jobs:**
  - Standards engine: runs controls from FSBP, CIS, PCI DSS, and NIST and produces a security score.
  - Aggregator: ingests findings from GuardDuty, Macie, Inspector, Config, and partners, all in the **AWS Security Finding Format (ASFF)**.
- **Cross-Region aggregation:** choose one home Region; linked Regions replicate findings (and their updates) into it. Build EventBridge rules, ticketing, and dashboards once, there.
- **GuardDuty facts:**
  - Pulls its CloudTrail, flow, and DNS telemetry directly from AWS infrastructure. You do not have to turn those logs on, and turning them off does not blind it.
  - **Auto-enable** from the delegated administrator covers every new member account automatically.
  - Protection plans are switched on separately: S3, EKS, Runtime Monitoring (agent-based, EC2/ECS/EKS), Malware Protection (EBS scans), RDS, and Lambda.
  - Suppression rules auto-archive known-benign findings, such as your own authorized scanner.
- **Security Lake:** a data lake in your account that normalizes sources into **OCSF**, stored as Parquet on S3. It stores and normalizes but never raises alerts. Data-access subscribers (SIEMs) read new objects; query-access subscribers use Athena. Retention is yours to set.
- **Alerting split:**
  - EventBridge routes discrete findings by severity, for example High/Critical to SNS paging and everything else to a ticket queue.
  - CloudWatch handles rates: metric filters turn log patterns into metrics.
  - **Anomaly detection** learns a band from history and fits metrics that have no clean fixed threshold. Treat a breach of the band as a reason to investigate, not a verdict.
- **Recurring assessment, by layer:**

| Layer                                     | Mechanism                                                                  |
| ----------------------------------------- | -------------------------------------------------------------------------- |
| Resource configuration                    | AWS Config conformance packs (rules plus remediation, deployable org-wide) |
| Account posture against a named benchmark | Security Hub standards (needs Config recording on)                         |
| State inside the instance                 | Systems Manager State Manager associations                                 |

📖 Full lesson: [Designing Security Monitoring and Alerting Across an AWS Organization](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-alerting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 1.2 Design and implement logging solutions

| Question in the stem                                       | Log source                                                      |
| ---------------------------------------------------------- | --------------------------------------------------------------- |
| Who deleted the bucket / changed the policy                | CloudTrail management events (on by default)                    |
| Which object was read, which function invoked              | CloudTrail data events (off by default, scope with selectors)   |
| Was the connection accepted or rejected                    | VPC Flow Logs (metadata only, no payloads)                      |
| Traffic between VPCs or to on-premises through a hub       | Transit gateway flow logs                                       |
| Which domain did the instance look up                      | Route 53 Resolver query logs                                    |
| Which WAF rule matched and what action ran                 | AWS WAF logs (destination name must start with `aws-waf-logs-`) |
| Who did what to the Kubernetes API                         | EKS control plane audit log (CloudWatch Logs)                   |
| Per-request client IP and TLS version at the load balancer | ELB access logs (S3 only)                                       |

- **Data events cost more.** Turning them on for every bucket is usually the wrong option; target the sensitive buckets or functions with advanced event selectors.
- **Multi-Region trails** catch activity in Regions you never use, which is where attackers like to hide.
- **Organization trail:** set up once in the management account (or a CloudTrail delegated admin account), it covers current and future members, and member accounts cannot stop, change, or delete it. CloudTrail delivery to S3 is not instant, so pair it with CloudWatch Logs delivery when you need fast alerting.
- **Flow log details:**
  - Custom fields worth knowing: `pkt-srcaddr`/`pkt-dstaddr` show the real address behind a NAT gateway, and `tcp-flags` exposes SYN scans.
  - Never captured: traffic to the Amazon DNS resolver, instance metadata (169.254.169.254), and DHCP.
- **Central log archive account:** logs leave the account that produced them, so compromising that account cannot erase them. S3 is the cheap durable archive; CloudWatch Logs is the working store for alarms and interactive queries. Many sources go to both.
- **SIEM bridge:** a subscription filter streams a log group to Kinesis Data Streams, Firehose, or Lambda. Cross-account streaming uses a CloudWatch Logs destination with a resource policy in the receiving account. Security Lake is the managed alternative when the need is many sources across many accounts.
- **Protecting the archive:**
  - The bucket policy lets `cloudtrail.amazonaws.com` call `s3:GetBucketAcl` and `s3:PutObject`, with the `bucket-owner-full-control` ACL condition. Add `aws:SourceArn` or `aws:SourceAccount` to stop a confused deputy.
  - With SSE-KMS, CloudTrail needs `kms:GenerateDataKey` in the key policy, and analysts need `kms:Decrypt`, or Athena fails even with S3 read access.
  - Add an explicit deny on `s3:DeleteObject` and versioning. Object Lock **compliance** mode is true WORM, even for root; governance mode can be bypassed with a permission.
  - **Log file integrity validation** delivers signed, chained digest files of SHA-256 hashes every hour; `validate-logs` proves nothing was changed or removed.
- **Retention:** lifecycle rules move old logs to Glacier classes and expire them; line up expiry with the Object Lock period. CloudWatch Logs groups never expire unless you set retention.
- **Query tool:** Athena runs SQL across long histories held in S3 (partition by date and Region); Logs Insights suits fresh data sitting in log groups.

📖 Full lesson: [Designing Security Logging Solutions: CloudTrail, Flow Logs, Central Archives](https://www.savemycert.com/revision/aws-security-specialty/aws-security-logging-solutions/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 1.3 Troubleshoot security monitoring, logging, and alerting solutions

- **Triage order:** source (was the event generated?) then delivery (does the producer still have write permission?) then destination (bucket, log group, or key policy) then consumer (rule, alarm, subscriber). Later stages fail without any error, so do not skip ahead.
- The right answer is almost always the one permission or setting that changed, not "rebuild the trail, detector, or rule".

| Symptom                               | Look first at                                                                    |
| ------------------------------------- | -------------------------------------------------------------------------------- |
| CloudTrail objects stopped arriving   | `LatestDeliveryError` in trail status, then the bucket policy and KMS key policy |
| No S3 object or Lambda invoke records | Data event selectors                                                             |
| Flow log empty                        | Delivery role or bucket policy; NODATA vs SKIPDATA                               |
| GuardDuty quiet in one Region         | Detector enabled there? Suppression rules, trusted IP lists                      |
| Findings missing from home Region     | Linked Regions in Security Hub cross-Region aggregation                          |
| EventBridge rule never fires          | Rule Region vs finding Region; pattern vs real event JSON                        |
| Alarm never paged                     | Filter pattern and casing, statistic, SNS subscription, topic key                |
| Compliance data frozen                | Config recorder and delivery channel status                                      |

- **CloudTrail:** a trail can report "logging" and still deliver nothing. Common causes: an `aws:SourceArn` condition naming the wrong trail, a tightened key policy, or a renamed bucket. If logging is off, look for a `StopLogging` call. Event history and CloudTrail Lake are unaffected by S3 delivery failures, so use them to check the gap.
- **Flow logs:**
  - For delivery to CloudWatch Logs, the flow log's IAM role needs a trust policy for `vpc-flow-logs.amazonaws.com` plus permission to create streams and put events.
  - With an S3 destination there is no role; the bucket policy must allow `delivery.logs.amazonaws.com`.
  - NODATA means no traffic in the interval; SKIPDATA means records were lost.
- **CloudWatch Logs:** services such as Resolver query logging need a log group resource policy. For subscription filters, Kinesis and Firehose targets need a role that CloudWatch Logs assumes, and a Lambda target needs a resource policy.
- **GuardDuty silence has four causes:**
  - The detector is off in that Region or account.
  - A suppression rule archived the finding (it is still generated).
  - A trusted IP list stopped the finding from being generated at all.
  - The protection plan for that finding type is off.
  - Also confirm the member is enabled, not just invited.
- **Security Hub gaps:**
  - The standard or control is disabled.
  - The product integration is off.
  - Partner findings are not valid ASFF and get rejected.
  - The Region is not linked, or you are not in the delegated administrator account.
- **EventBridge:** findings emit in their own Region, so a rule only in us-east-1 misses us-west-2. Patterns are exact: the string `"8"` does not match the number 8. The SNS topic policy must allow `events.amazonaws.com`. Test with GuardDuty sample findings and alarm on failed invocations.
- **Alarms:**
  - Metric filters are case-sensitive and never backfill.
  - Alarm a count metric on Sum, not Average.
  - Check how missing data is treated.
  - A pending subscription receives nothing.
  - An SNS topic encrypted with `aws/sns` cannot receive alarm or EventBridge publishes. Use a customer managed key that grants the publisher `kms:GenerateDataKey*` and `kms:Decrypt`.

📖 Full lesson: [Troubleshooting Security Monitoring, Logging, and Alerting on AWS](https://www.savemycert.com/revision/aws-security-specialty/aws-security-monitoring-troubleshooting/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
