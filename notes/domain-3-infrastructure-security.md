# Domain 3: Infrastructure Security (18%)

Infrastructure Security covers controls at the network edge, on compute workloads, and inside the VPC. Questions match a threat or requirement to the right layer, then ask why legitimate traffic broke or why an attack still got through.

## 3.1 Design, implement, and troubleshoot security controls for network edge services

- **Where WAF attaches:** CloudFront, ALB, API Gateway REST API stages, AppSync, and a few others. **Not EC2 and not NLB**, so a workload behind an NLB has no WAF insertion point unless you put CloudFront in front of it.
- **Scope trap:** a web ACL for CloudFront is created with global scope in us-east-1. Regional web ACLs must sit in the same Region as the ALB, API, or AppSync resource. If the rules exist but nothing is protected, check scope and association.
- **Evaluation:** rules run by priority, lowest number first. Evaluation stops at the first Allow or Block; a Count match is recorded and evaluation carries on. If nothing matches, the default action applies.
- **Rule sources:**
  - AWS Managed Rules for fast OWASP-style coverage: Core rule set, Known bad inputs, SQL database, Amazon IP reputation, Anonymous IP.
  - Marketplace vendor groups are how you use "third-party WAF rules".
  - Custom rules match request parts, IP sets, geography, and regex, with text transformations against simple evasion.
- **Scope-down statements** narrow what a rule considers. Rate-limit only `POST /login`, or run Bot Control only on the paths that need it (which also controls its cost).
- **Rate-based rules** stop floods of requests that each look normal. Counting is per aggregation key, source IP by default. If the web ACL is on a resource behind a proxy, key on the forwarded-IP header, or every client looks like the proxy. Custom keys handle distributed attacks.
- **Softer actions:** CAPTCHA and Challenge slow abuse on login or signup without blocking people outright. **Bot Control** sorts verified crawlers from scrapers.
- **Tuning without an outage:**
  - Run new rules or groups in Count, review the matches, then switch to Block.
  - For a false positive, filter WAF logs for the BLOCK, read `terminatingRuleId`, and override that single rule to Count or add a higher-priority exception. Do not remove the whole managed group.

| Capability | Shield Standard                      | Shield Advanced                                                                 |
| ---------- | ------------------------------------ | ------------------------------------------------------------------------------- |
| Cost       | Free, automatic                      | Paid, one-year commitment                                                       |
| Coverage   | Common L3/4 attacks on all resources | Enrolled CloudFront, Route 53, Global Accelerator, ALB, CLB, Elastic IPs        |
| L7         | None                                 | Automatic application-layer mitigation (requires a WAF web ACL on the resource) |
| Detection  | Baseline                             | Health-based, using Route 53 health checks                                      |
| People     | None                                 | 24/7 Shield Response Team; proactive engagement needs health checks             |
| Bill       | None                                 | Credits for attack-driven scaling charges                                       |

- **CloudFront as a control:**
  - S3 origins: use OAC. The bucket policy allows only the CloudFront service principal, with `AWS:SourceArn` naming your distribution.
  - Viewer protocol policy forces HTTPS, the security policy sets the minimum TLS version, and the origin protocol policy set to HTTPS-only encrypts the second hop.
  - Signed URLs cover one object; signed cookies cover many.
  - Geo restriction works for whole countries; a WAF geo-match rule is needed for country plus path logic.
- **Locking an ALB origin to CloudFront takes two layers:**
  1. The security group allows only the managed prefix list `com.amazonaws.global.cloudfront.origin-facing` and has no `0.0.0.0/0` rule.
  2. The distribution adds a secret header, and an ALB listener rule forwards only when it matches (the default action returns 403). The prefix list alone still admits **other customers' distributions**, which bypass your web ACL.
- **API Gateway:**
  - Throttling and usage plans limit rates. API keys meter clients; they do not authenticate them.
  - Resource policies filter callers by IP, VPC or endpoint, or account.
  - For mTLS, disable the default `execute-api` endpoint or clients can skip it.
- **Attacks still getting through?** Check association and scope, rules left in Count, a threshold above the attacker's per-key rate, request-body inspection limits, and an early Allow rule.

📖 Full lesson: [Edge Security on AWS: WAF, Shield, and CloudFront as Controls](https://www.savemycert.com/revision/aws-security-specialty/aws-edge-security-waf-shield-cloudfront/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 3.2 Design, implement, and troubleshoot security controls for compute workloads

- **IMDSv2:** a token from a PUT with a custom header is required before any metadata read. Typical SSRF bugs can only send simple GETs, so they cannot fetch role credentials.
  - Enforce it with `HttpTokens=required`, `ImdsSupport=v2.0` on the AMI, account-level defaults, and the `ec2:MetadataHttpTokens` condition in an SCP; detect drift with Config.
  - Containers on EC2 that use the instance's IMDS need a hop limit of 2.
  - Prefer instance roles over access keys on any host.
- **Golden images:** EC2 Image Builder pipelines harden (for example with STIG components), test, and distribute AMIs on a schedule. For running fleets, Patch Manager applies baselines by patch group during maintenance windows and reports compliance.
- **Admin access:** Session Manager and EC2 Instance Connect replace inbound SSH with audited, IAM-gated sessions. Turn on EBS encryption by default in each Region.
- **Amazon Inspector** runs continuously once enabled (org-wide through a delegated administrator):
  - EC2: scanned through SSM; agentless snapshot assessment covers hosts SSM does not manage.
  - ECR enhanced scanning: scans on push and rescans stored images when new CVEs appear.
  - Lambda: standard scanning covers dependencies; code scanning covers your own code, including embedded secrets.
  - Prioritize by the **Inspector score**, which adjusts CVSS for reachability and exploit availability.
  - Remediation loop: findings go to EventBridge, which triggers Patch Manager or an Image Builder rebuild.
  - For code in the pipeline, the exam guide names Amazon Q Developer and CodeGuru Security.
- **ECR supply chain:**
  - Enhanced scanning.
  - **Tag immutability**, so nobody can push a new image as `:prod`. Referencing images by digest is stricter still.
  - Repository policies grant cross-account pull only, with push limited to CI/CD.
  - KMS encryption, and lifecycle rules that expire stale images.

|                    | ECS task execution role                                                | ECS task role                              |
| ------------------ | ---------------------------------------------------------------------- | ------------------------------------------ |
| Used by            | ECS agent / Fargate                                                    | Your application code                      |
| When               | Task startup                                                           | Runtime API calls                          |
| Typical grants     | ECR pull, CloudWatch Logs writes, secrets named in the task definition | Whatever the app needs (S3, DynamoDB, SQS) |
| Wrong role symptom | Task never starts (`ResourceInitializationError`)                      | AccessDenied from the running app          |

- **Fargate** isolates each task on its own kernel. Also set `readonlyRootFilesystem` and run as a non-root user.
- **EKS:**
  - Give pods their own identity with **IRSA** (OIDC, `AssumeRoleWithWebIdentity`) or **EKS Pod Identity**, never a wider node role.
  - Control-plane logs are off by default; audit and authenticator logs answer "who did what".
  - Prefer a private API endpoint, or restrict the public one by CIDR.
- **Lambda:**
  - The execution role controls what the function can do. The resource-based policy controls who may invoke it.
  - Add `aws:SourceArn` and `aws:SourceAccount` conditions to service grants to prevent a confused deputy.
  - VPC attachment governs egress only and removes default internet access.
- **Troubleshooting:**
  - Instance missing from Fleet Manager (and so from Inspector): check the SSM Agent, then `AmazonSSMManagedInstanceCore` on the instance profile, then endpoints for `ssm`, `ssmmessages`, `ec2messages` (or NAT).
  - Task cannot load its secret: check the execution role (`GetSecretValue`, plus `kms:Decrypt` for a customer managed key), ECR pull permissions, and the private path: interface endpoints (`secretsmanager`, `ecr.api`, `ecr.dkr`) and S3 for image layers.
  - Lambda invoke denied: the resource policy is at fault, not the execution role.

📖 Full lesson: [Securing Compute Workloads: EC2, Containers, and Lambda](https://www.savemycert.com/revision/aws-security-specialty/aws-compute-workload-security/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 3.3 Design and troubleshoot network security controls

| Control          | Scope                 | Unique strength                            | Pick it for                                               |
| ---------------- | --------------------- | ------------------------------------------ | --------------------------------------------------------- |
| Security group   | ENI                   | Stateful; references other SGs as sources  | Tight flows between tiers                                 |
| Network ACL      | Subnet                | Stateless, numbered, explicit deny         | Blocking a CIDR, subnet guardrails, cutting live sessions |
| Network Firewall | Routed traffic, L3–L7 | Suricata rules, SNI/Host domain lists, IPS | Egress allow lists, central inspection                    |
| DNS Firewall     | VPC resolver queries  | Blocks a domain before any connection      | Cheap domain walled garden, DNS exfiltration              |

- **SG references** survive Auto Scaling and IP changes. NACLs must allow ephemeral ports for return traffic.
- **Tiers:** public (IGW route; load balancers and NAT only), private (default route to NAT), isolated (no IGW or NAT route; reaches AWS services through endpoints). Give each tier its own route table.
- **East/west matters:** attackers move laterally, so a perimeter-only answer is wrong. Use SG references, NACLs, and Transit Gateway route tables. Network Access Analyzer and Inspector reachability findings expose unintended paths.
- **VPC endpoints:**
  - A gateway endpoint (S3, DynamoDB only) is a route-table entry, free, and usable only inside that VPC.
  - An interface endpoint is a PrivateLink ENI with security groups, also reachable from peered or on-premises networks.
  - **Endpoint policies** create a data perimeter: allow only approved buckets, `aws:PrincipalOrgID` (only your identities) and `aws:ResourceOrgID` (only your resources).
- **Network Firewall:**
  - It inspects only what routing sends through it, using endpoints in dedicated subnets per AZ.
  - In the distributed model, an IGW ingress route table covers the inbound direction.
  - Stateless rules match 5-tuples; stateful rules match domains by SNI or Host without decryption.
  - In strict order, rules run exactly as you list them, so a broad pass placed above a drop lets traffic through.
- **Egress:** NAT grants outbound access but filters nothing.
  - Network Firewall domain allow list in the path.
  - DNS Firewall for lookups (it cannot see direct-to-IP traffic or external resolvers).
  - Block outbound 53 except to the VPC resolver.
- **Hybrid:** Direct Connect is unencrypted by default; add MACsec or a VPN over it. Verified Access gives VPN-less, identity- and posture-checked app access.
- **Transit Gateway:**
  - Segment with multiple route tables through association and propagation. Production spokes should not learn each other's routes.
  - Centralized inspection: spokes default-route to an inspection VPC running Network Firewall.
  - Enable **appliance mode** on that attachment, or return traffic can land in a different AZ and be dropped by a firewall that never saw the SYN.
- **Troubleshooting:**
  - Flow logs showing inbound ACCEPT then outbound REJECT point to a NACL return-port block; a single REJECT points to a security group.
  - AccessDenied from inside the VPC only points to the endpoint policy.
  - Bypassed inspection is a routing problem: a subnet still routing to NAT, a missing ingress route table, the wrong TGW association, or appliance mode off.
  - Reachability Analyzer names the blocking component; Traffic Mirroring captures payloads.

📖 Full lesson: [Network Security Controls: SGs, NACLs, Network Firewall, and Egress](https://www.savemycert.com/revision/aws-security-specialty/aws-network-security-controls/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
