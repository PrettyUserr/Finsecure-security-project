# FinSecure Asset Inventory & Classification
*Based on NIST SP 800-60*

## Systems & Applications

| Asset | Type | Confidentiality | Integrity | Availability | Reason |
|-------|------|----------------|-----------|--------------|--------|

| Mobile/Web Banking App | Customer-facing app | High | High | High | Handles logins, balances, transfers — compromise exposes sensitive data |


| Payment Processing API | Application/API | High | High | High | Processes transactions — tampering leads to financial loss and fraud |


| KYC Verification System | Identity verification | High | High | Moderate | Stores passports, IDs — temporary downtime doesn't stop all operations |


| Fraud Detection System | Security system | High | High | High | If unavailable, fraudulent activity goes undetected |


| Customer Support Portal | Customer service | Moderate | Moderate | Moderate | Contains tickets and account info — less critical than transaction systems |


| HR System | Internal business | High | High | Moderate | Stores employee records, salaries, contracts |
| Finance & Accounting System | Internal business | High | High | High | Contains payroll, invoices, financial reports |


| Email (Gmail) | Communication | High | High | High | Contains sensitive comms, password resets, invoices |
| Slack | Communication | Moderate | Moderate | Moderate | Internal discussions — less sensitive than email |
| Admin Dashboard | Internal management | High | High | High | Manages customer accounts — unauthorized access would be severe |


| Document Storage (S3/Drive) | File storage | High | High | Moderate | Stores policies, contracts, internal documents |


| AWS Cloud Environment | Cloud infrastructure | High | High | High | Hosts all production systems — compromise affects entire business |


| CI/CD Pipeline (GitHub Actions) | Dev infrastructure | High | High | Moderate | Deploys code to production — compromise could introduce malicious code |


| Monitoring & Logging | Security operations | Moderate | High | High | Logs support investigations and attack detection |


| Backup Systems | Disaster recovery | High | High | High | Enables recovery from ransomware, deletion, or system failure |

## Data Classification

| Data Type | Confidentiality | Integrity | Availability | Reason |
|-----------|----------------|-----------|--------------|--------|
| Customer PII | High | High | Moderate | Must be protected for privacy law compliance |
| KYC Documents | High | High | Moderate | Identity documents must remain accurate and confidential |
| Payment Card Details | High | High | High | Exposure leads to fraud and failed transactions |
| Bank Account Details | High | High | High | Core financial data requiring strongest protection |
| Transaction History | High | High | High | Must remain confidential, accurate, and accessible |
| Employee Records | High | High | Moderate | Personal info, payroll, employment contracts |
| API Keys & Credentials | High | High | High | Stolen credentials give attackers full system access |

## Overall Security Category

| Category | Level |
|----------|-------|
| Confidentiality | High |
| Integrity | High |
| Availability | High |

> FinSecure processes financial transactions and stores highly sensitive customer data. A breach affecting any of these three categories could result in financial loss, regulatory penalties, reputational damage, and service disruption.

---
*Documented by: Ibukun Priscilla Olaniyan | Cloud Security Engineer, FinSecure Simulation*
*Day 2 of 30*