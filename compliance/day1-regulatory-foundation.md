# Day 1 — Regulatory Foundation
**FinSecure Cloud Security | Compliance Documentation**

---
## What Data Does FinSecure Collect and Process?

FinSecure handles two categories of data: personal data and financial data.
1. Personal data: includes customer names, contact details, government-issued ID (collected during KYC verification), device information, and login activity used for fraud detection.

2.Financial data: includes payment card and bank account details, transaction history, and account credentials.

Under GDPR, FinSecure is only permitted to collect data that is strictly necessary for a defined purpose, process it on a lawful basis, and protect it throughout its entire lifecycle.


## GDPR Article 32 — Technical Requirements

Article 32 does not prescribe a fixed set of security tools. Instead, it requires FinSecure to implement measures appropriate to the risk level of the data being processed.

In practice, this means:
- Encryption and pseudonymisation of personal data where appropriate
- Confidentiality, integrity, availability, and resilience of all systems processing customer data
- Backup and disaster recovery procedures to restore data quickly after an incident
- Regular testing and review of security controls to ensure they remain effective
- Access controls ensuring only authorised personnel can access sensitive data

The standard is proportionality — the higher the risk, the stronger the controls required.

---

## PSD2 — Strong Customer Authentication (SCA)

PSD2 requires FinSecure to verify a customer's identity using at least two independent factors before approving electronic payments. These factors must come from separate categories and they include:

1. Something you know e.g Password, PIN..
2. Something you have e.g Mobile phone, hardware tokens..
3.  Something you are e.g Fingerprint, facial recognition..

For FinSecure, this means all high-risk payment flows must include multi-factor authentication. SCA reduces fraud exposure and ensures only the legitimate account holder can authorise transactions.

---

*Documented by: Ibukun Priscilla Olaniyan | Cloud Security Engineer, FinSecure Simulation*
*Date: Day 1 of 30*

