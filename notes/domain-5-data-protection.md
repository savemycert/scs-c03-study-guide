# Domain 5: Data Protection (18%)

This domain covers encryption on the wire, encryption and immutability at rest, and custody of secrets, sensitive data, and key material. Most questions come down to who controls the key, where TLS ends, and which policy layer is quietly blocking access.

## 5.1 Design and implement controls for data in transit

- **ACM public certificates:**
  - Free, and DNS validation is the default. Managed renewal re-checks the validation CNAME, so **deleting that record breaks the next renewal**.
  - Email validation needs a person to approve every renewal, so it is wrong in any automation question.
  - **ACM never renews imported certificates.** Alarm on `DaysToExpiry` or use the `acm-certificate-expiration-check` rule.
- **Where certificates can go:**
  - Standard ACM certificates keep their private key inside ACM, so they attach only to ELB, CloudFront, and API Gateway, never to an EC2 instance.
  - **CloudFront needs its certificate in us-east-1.**
  - When a host needs the key, use ACM exportable certificates (a paid option) or AWS Private CA.
- **AWS Private CA:**
  - For certificates trusted only by your own endpoints (internal services, mTLS clients). The root CA signs only subordinates, which do the issuing, so a compromised issuer is replaceable.
- **Refuse plaintext on the server side:**

| Service                | Enforcement                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| S3                     | Bucket policy `Deny` when `aws:SecureTransport` is false; `s3:TlsVersion` to require a minimum version                             |
| ALB / NLB              | Listener security policy sets the minimum TLS version and ciphers; port 80 redirects to HTTPS                                      |
| CloudFront             | Viewer protocol policy (client leg), origin protocol policy (origin leg), and a security policy for the minimum viewer TLS version |
| RDS                    | `rds.force_ssl` (PostgreSQL, SQL Server); `require_secure_transport` (MySQL, MariaDB)                                              |
| Redshift / ElastiCache | `require_ssl`; in-transit encryption flag on the replication group                                                                 |

- **Where TLS ends:**

| Pattern                        | Decrypted at            | End to end?     |
| ------------------------------ | ----------------------- | --------------- |
| ALB + HTTPS target group       | ALB, then re-encrypted  | No (hop by hop) |
| NLB **TCP** listener           | Target only             | Yes             |
| NLB **TLS** listener           | NLB                     | No              |
| CloudFront + HTTPS-only origin | Edge, then re-encrypted | No              |

- **Certificate validation on the second hop:**
  - The ALB **does not validate target certificates**, so self-signed certificates on instances work. They encrypt the hop but do not authenticate it.
  - CloudFront **does** validate the origin certificate against the origin domain name.
  - Cue: "TLS must not be decrypted between client and instance" rules out the ALB and CloudFront and points to an NLB TCP passthrough. **The listener type decides, not the load balancer type.**
- **Mutual TLS:**
  - **API Gateway mTLS** is set on a custom domain, with a truststore PEM bundle stored in S3.
  - Disable the default `execute-api` endpoint, or clients can skip the check.
  - API Gateway does not check CRLs or OCSP, so revoking trust means updating the truststore.
  - An ALB supports mTLS in verify mode (the ALB validates the chain) or passthrough mode (targets receive the client certificate in headers).
- **Hybrid paths:**
  - Site-to-Site VPN is IPsec, so it is always encrypted.
  - **Direct Connect is private but unencrypted by default.** Use **MACsec** where the dedicated connection supports it, or IPsec VPN over the circuit.
  - AWS encrypts inter-Region peering traffic (VPC and Transit Gateway) on its backbone, and supported Nitro instances encrypt traffic between themselves.
  - Replace FTP with **Transfer Family** (SFTP or FTPS).
- **Private access (exam guide names):** PrivateLink and VPC endpoints keep traffic off the internet; Client VPN is remote-user VPN into a VPC; Verified Access gives application access without a VPN, based on identity and device posture.
- **Troubleshooting:**
  - An expired "managed" certificate means the CNAME was deleted or the certificate was imported.
  - Legacy clients failing after a TLS minimum is raised get connection resets, not error pages. **Check `ssl_protocol` and `ssl_cipher` in the ALB access logs before you raise the minimum.**
  - A client that sends no SNI receives the default certificate and fails with a hostname mismatch.
  - A CloudFront redirect loop happens when the origin protocol policy is HTTP-only but the origin redirects to HTTPS.

📖 Full lesson: [Data in Transit on AWS: TLS, ACM, and End-to-End Encryption Design](https://www.savemycert.com/revision/aws-security-specialty/aws-data-in-transit-tls-acm/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 5.2 Design and implement controls for data at rest

|                           | AWS owned   | AWS managed (`aws/<service>`) | Customer managed         |
| ------------------------- | ----------- | ----------------------------- | ------------------------ |
| Visible in your account   | No          | Yes, read-only                | Yes                      |
| Edit key policy           | No          | No                            | Yes                      |
| Cross-account use         | No          | **No**                        | Yes                      |
| Rotation                  | AWS decides | Yearly, fixed                 | Optional, you control it |
| Logged in your CloudTrail | No          | Yes                           | Yes                      |

- **Choose a customer managed key** whenever the stem mentions cross-account sharing, key-level audit, or revoking a service's access to data.
- **The key policy is the root of trust.**
  - The default statement giving the account principal `kms:*` is what lets IAM policies work on the key.
  - Remove it carelessly and the key can become unmanageable, needing AWS Support to recover.
- **Cross-account KMS access needs both sides:** the key policy allows the external account, and that account's IAM allows the key ARN. `aws:PrincipalOrgID` in the key policy covers a whole organization.
- **Grants** are the third access path, mostly for services such as EBS during volume attach.
  - `kms:CreateGrant` is a delegation right. Scope it with `kms:GrantIsForAWSResource` and audit it the way you audit `iam:PassRole`.
- **Envelope encryption:**
  - `Encrypt` accepts at most 4 KB, so bulk data uses `GenerateDataKey`. You get a plaintext data key and an encrypted copy, encrypt locally, discard the plaintext, and store the encrypted copy.
  - Disabling the KMS key makes every stored data key useless.
- **Encryption context:** non-secret authenticated data that must match exactly on decrypt; logged in CloudTrail and enforceable with `kms:EncryptionContext:` keys.
- **Rotation:**
  - Rotation adds new key material and keeps the old; the key ID and ARN stay the same.
  - **Existing data is never re-encrypted**, so rotation does not repair a past compromise.
  - Imported key material has no automatic rotation.
- **Multi-Region keys:** replicas share key ID and material (no re-encryption across Regions) but each has its own key policy.
- **Deletion:**
  - Waiting period of **7 to 30 days** (default 30). The key is unusable but can be recovered with `CancelKeyDeletion`.
  - After that, every ciphertext under the key is gone for good.
  - Disable first and watch CloudTrail for failures before you schedule deletion.
- **S3 encryption modes:**
  - **SSE-S3** is the free default, with no key you can audit or revoke.
  - **SSE-KMS** means every data-key use is authorized by policy and logged, at the cost of per-request charges and quota use.
  - **S3 Bucket Keys** cut KMS calls, cost, and throttling, but CloudTrail shows fewer per-object events.
  - To enforce a mode, set default encryption and add a bucket policy denying `PutObject` unless `s3:x-amz-server-side-encryption` is `aws:kms`. A second condition key pins the exact KMS key ID.
- **EBS and RDS:**
  - Encryption cannot be switched on in place. **Snapshot, copy with encryption, restore.**
  - Snapshots under `aws/ebs` cannot be shared. Re-encrypt with a customer managed key, share the copy, and update the key policy.
  - Encrypted snapshots cannot be made public.
  - Cross-Region copies need a key in the destination Region.
- **DynamoDB** is always encrypted. You only choose the key type, and you can change it on a live table.
- **Immutability, which encryption does not give you:**
  - **Object Lock** needs versioning. Governance mode can be bypassed with `s3:BypassGovernanceRetention`; compliance mode cannot be shortened by anyone, including root. Legal holds last until they are removed.
  - **Glacier Vault Lock** makes a vault policy immutable once it is locked.
  - For ransomware resilience, add versioning and cross-account AWS Backup copies.
- **Org-wide enforcement:** an SCP denying `ec2:CreateVolume` when `ec2:Encrypted` is false (preventive), plus `encrypted-volumes` and `rds-storage-encrypted` Config rules (detective).
- **KMS AccessDenied checklist:**
  1. The key policy, before IAM.
  2. Retired or revoked grants.
  3. An encryption context mismatch.
  4. The VPC endpoint policy, or `kms:ViaService` and `aws:sourceVpce` conditions.
  5. The key state: disabled or pending deletion breaks everything at once.
  - Throttling is a quota issue: Bucket Keys or a quota increase.

📖 Full lesson: [Encryption at Rest on AWS: KMS Keys, Key Policies, and Service Integration](https://www.savemycert.com/revision/aws-security-specialty/aws-encryption-at-rest-kms/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

## 5.3 Design and implement controls to protect confidential data, credentials, secrets, and cryptographic key materials

- **Secrets Manager or Parameter Store:**
  - Credentials that must rotate, cross accounts, replicate to other Regions, or be generated belong in Secrets Manager.
  - Encrypted configuration that changes only at deploy time belongs in a Parameter Store SecureString. The standard tier is free.
- **Rotation contract:**
  - The four Lambda steps are `createSecret` (new version staged `AWSPENDING`), `setSecret`, `testSecret`, and `finishSecret` (moves the `AWSCURRENT` label).
  - AWS supplies rotators for RDS, Redshift, and DocumentDB. Anything else needs a custom Lambda.
  - A leftover `AWSPENDING` version means a middle step failed.
- **Rotation strategies:**
  - **Single-user** changes the secret's own password, so in-flight connections can fail briefly.
  - **Alternating-users** swaps between two database users so a valid credential always exists. It needs a separate superuser secret.
- **Cross-account secret sharing needs two grants:** a resource policy on the secret, and `kms:Decrypt` in the policy of a **customer managed key**. `aws/secretsmanager` can never be shared. When one grant is missing, the error often surfaces from KMS.
- **Replicas** stay in sync with the primary, are read-only until promoted, and use a key in their own Region. Rotation runs only on the primary.
- **Private access:** the `secretsmanager` interface endpoint, plus `aws:SourceVpce` or `aws:SourceVpc` on the secret's resource policy.
- **Where secrets leak:** Git history, AMIs and snapshots, EC2 user data, and container image layers. **Always rotate first, then migrate.** Moving a leaked value into Secrets Manager does not make it invalid.
- **Macie:**
  - Managed and custom data identifiers, plus allow lists for known false positives.
  - **Automated sensitive data discovery** samples every bucket continuously and scores each one. Use it for "find PII across hundreds of buckets."
  - **Classification jobs** scan a defined scope thoroughly. Use them when an auditor wants a definitive answer.
  - Route findings (EventBridge, Security Hub) into tag-driven policy.
- **Data perimeter:** `aws:PrincipalOrgID` keeps outsiders out, `aws:ResourceOrgID` stops your principals writing outside the organization, and VPC-only access points give each application a narrow entry.
- **Encryption vs masking vs tokenization:**
  - Encryption is reversible by anyone with key access; masking redacts values when shown or logged; tokenization keeps the real value in a separate vault.
  - Named services: **CloudWatch Logs data protection policies** (unmasking needs `logs:Unmask`) and **SNS message data protection** (audit, de-identify, or deny).

| Custody level            | Material lives                                | Trade-off                                                                                                              |
| ------------------------ | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| KMS, AWS-generated       | KMS FIPS-validated HSMs                       | Automatic rotation and multi-Region keys; you trust AWS custody                                                        |
| Imported (BYOK)          | KMS HSMs, and you keep the original           | Provenance, an expiry you set, `DeleteImportedKeyMaterial`; no automatic rotation, and a lost copy cannot be recovered |
| Custom key store         | Your CloudHSM cluster                         | Single tenancy; you run availability and backups                                                                       |
| External key store (XKS) | Your HSM outside AWS, reached through a proxy | Material never enters AWS; every KMS call depends on your proxy                                                        |

- **Custody cues:** "Must never reside in AWS" points to XKS. "Sole-tenant HSM" points to a custom key store. "Auditable encryption" alone points to standard KMS.
- **Troubleshooting:**
  - A rotation Lambda in the VPC needs a route to Secrets Manager (an endpoint or NAT), a DB security group rule, and KMS permissions.
  - An app that fails after a successful rotation is using a cached secret. Re-fetch on auth failure or use the caching libraries with a TTL.

📖 Full lesson: [Protecting Secrets, Confidential Data, and Cryptographic Key Material](https://www.savemycert.com/revision/aws-security-specialty/aws-secrets-keys-confidential-data/?utm_source=github&utm_medium=readme&utm_campaign=scs-c03-study-guide)

[← Back to the study guide](../README.md)
