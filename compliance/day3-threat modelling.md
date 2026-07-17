Day 3 — Threat Modeling (STRIDE Framework)

Role: Cloud Security Engineer
Company: FinSecure (EU Fintech, 50 employees)
Framework: STRIDE
Primary Target Asset: Payment Processing API
Compliance Context: GDPR + PSD2


Why the Payment Processing API?

The Payment Processing API is internet-facing, handles the most sensitive customer transactions, and serves as the primary entry point to FinSecure's most critical data — customer PII, payment card details, bank account information, and KYC documents. A compromised API gives an attacker access to everything downstream.


STRIDE Threat Analysis

S — Spoofing

Threat:
An attacker could impersonate a legitimate customer or application by using stolen API credentials or authentication tokens.

Likelihood: High
Internet-facing APIs are frequent targets for credential theft, phishing, leaked API keys, and stolen access tokens.

Impact: High
A successful spoofing attack could allow unauthorized transactions, expose sensitive customer information, and damage customer trust while potentially leading to regulatory violations.

AWS Mitigations:


AWS IAM — enforce least-privilege permissions for applications and services
Amazon Cognito — secure user authentication and token management
AWS Secrets Manager — securely store and rotate API credentials
AWS WAF — block credential stuffing and common web attacks
MFA — for privileged users to reduce risk of compromised credentials



T — Tampering

Threat:
An attacker could modify transaction records, customer information, or application code by exploiting insecure APIs, compromised accounts, or vulnerabilities in the deployment pipeline.

Likelihood: Medium
While financial systems typically have strong controls, misconfigurations or compromised developer accounts could allow unauthorized changes to critical data.

Impact: High
Tampering with financial records or application code could lead to fraudulent transactions, inaccurate account balances, financial losses, and loss of customer confidence.

AWS Mitigations:


AWS IAM — restrict who can modify resources using least-privilege access
Amazon S3 Versioning — preserve previous versions and recover from unauthorized changes
AWS CloudTrail — record all API activity and configuration changes for auditing
AWS CodePipeline + CodeBuild — approval workflows to ensure only authorized code is deployed
AWS KMS — protect data integrity through encryption



R — Repudiation

Threat:
A customer, employee, or attacker could deny performing an action — such as initiating a transaction or modifying a resource — if sufficient audit logs are unavailable or incomplete.

Likelihood: Medium
Without centralized logging and monitoring, it may be difficult to prove who performed specific actions.

Impact: High
Lack of reliable audit evidence could delay incident investigations, increase compliance risks, and complicate fraud investigations.

AWS Mitigations:


AWS CloudTrail — log all AWS API activity
Amazon CloudWatch Logs — centralize application and system logs
AWS Config — record configuration changes over time
Amazon S3 with versioning and retention policies — securely store audit logs
IAM user and role logging — for full accountability



I — Information Disclosure

Threat:
Sensitive customer or company information could be exposed through misconfigured cloud storage, insecure APIs, compromised credentials, or excessive permissions.

Likelihood: High
Data exposure is one of the most common cloud security risks, particularly when storage buckets, databases, or IAM permissions are misconfigured.

Impact: High
Disclosure of customer PII, payment information, or KYC documents could result in identity theft, financial fraud, regulatory penalties, and reputational damage.

AWS Mitigations:


Amazon S3 Block Public Access — prevent accidental public exposure
AWS KMS — encrypt sensitive data at rest
TLS/HTTPS — encrypt data in transit
AWS IAM — enforce least-privilege access
Amazon Macie — identify and monitor sensitive data stored in AWS



D — Denial of Service

Threat:
Attackers could overwhelm FinSecure's applications or APIs with excessive requests, preventing legitimate customers from accessing banking services.

Likelihood: High
Internet-facing financial services are frequent targets of denial-of-service attacks.

Impact: High
Service disruption could prevent customers from making payments or accessing their accounts, leading to financial and reputational damage.

AWS Mitigations:


AWS Shield Standard — automatic protection against common DDoS attacks
AWS WAF — filter malicious requests and apply rate limiting
Amazon CloudFront — distribute traffic and improve resilience
Elastic Load Balancing (ELB) — distribute incoming traffic across multiple resources
EC2 Auto Scaling — automatically increase capacity during traffic spikes



E — Elevation of Privilege

Threat:
An attacker could exploit excessive IAM permissions, compromised administrator accounts, or application vulnerabilities to gain higher levels of access than intended.

Likelihood: Medium
Privilege escalation often requires exploiting existing weaknesses such as overly permissive IAM policies or software vulnerabilities.

Impact: High
An attacker with elevated privileges could access sensitive customer data, modify cloud resources, disable security controls, or take control of production systems.

AWS Mitigations:


AWS IAM — enforce least privilege and role-based access control (RBAC)
IAM Access Analyzer — identify overly permissive policies and unintended access
MFA — for all privileged accounts
AWS Organizations SCPs — restrict actions across AWS accounts
Amazon GuardDuty — detect suspicious behavior and potential privilege escalation attempts



Risk Summary

STRIDE Category -- Likelihood-- Impact-- Priority-- Spoofing-- High-- High-- Critical
Information Disclosure -- High-- High-- Critical
Denial of Service -- High --High --Critical
Tampering-- Medium -- High --High 
Repudiation -- Medium-- High-- High
Elevation of Privilege --Medium --High -High



*Documented by: Ibukun Priscilla Olaniyan | Cloud Security Engineer, FinSecure Simulation*
*Day 2 of 30*