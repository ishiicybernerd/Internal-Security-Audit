# 🔐 Botium Toys — Internal Security Audit

**Course:** Google Cybersecurity Certificate — Play It Safe: Manage Security Risks  
**Audit Type:** Controls & Compliance Assessment  
**Risk Score:** 8/10 (High)

---

## 📋 Controls Assessment Checklist

| Yes | No | Control |
|---|---|---|
| | ✅ | Least Privilege |
| | ✅ | Disaster Recovery Plans |
| | ✅ | Password Policies |
| | ✅ | Separation of Duties |
| ✅ | | Firewall |
| | ✅ | Intrusion Detection System (IDS) |
| | ✅ | Backups |
| ✅ | | Antivirus Software |
| | ✅ | Manual Monitoring, Maintenance & Intervention for Legacy Systems |
| | ✅ | Encryption |
| | ✅ | Password Management System |
| ✅ | | Locks (Offices, Storefront, Warehouse) |
| ✅ | | Closed-Circuit Television (CCTV) Surveillance |
| ✅ | | Fire Detection/Prevention (fire alarm, sprinkler system, etc.) |

---

## 📋 Compliance Checklist

### Payment Card Industry Data Security Standard (PCI DSS)

| Yes | No | Best Practice |
|---|---|---|
| | ✅ | Only authorized users have access to customers' credit card information. |
| | ✅ | Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. |
| | ✅ | Implement data encryption procedures to better secure credit card transaction touchpoints and data. |
| | ✅ | Adopt secure password management policies. |

---

### General Data Protection Regulation (GDPR)

| Yes | No | Best Practice |
|---|---|---|
| | ✅ | E.U. customers' data is kept private/secured. |
| ✅ | | There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. |
| ✅ | | Ensure data is properly classified and inventoried. |
| ✅ | | Enforce privacy policies, procedures, and processes to properly document and maintain data. |

---

### System and Organizations Controls (SOC Type 1 & Type 2)

| Yes | No | Best Practice |
|---|---|---|
| | ✅ | User access policies are established. |
| | ✅ | Sensitive data (PII/SPII) is confidential/private. |
| ✅ | | Data integrity ensures the data is consistent, complete, accurate, and has been validated. |
| | ✅ | Data is available to individuals authorized to access it. |

---

## 📝 Recommendations to the IT Manager

**To:** IT Manager, Botium Toys  
**From:** Security Analyst  
**Re:** Post-Audit Security Recommendations  
**Priority:** High — Risk Score 8/10

---

### 🔴 Critical — Implement Immediately

**1. Least Privilege & Separation of Duties**  
All employees currently have unrestricted access to internal data, including cardholder data and customer PII/SPII. Access must be scoped strictly to what each role requires. Separation of duties should also be enforced so that no single individual has end-to-end control over a sensitive process. These two controls directly reduce the risk of insider threats and accidental data exposure.

**2. Encryption**  
Customer credit card information is accepted, processed, transmitted, and stored locally without any encryption. Implementing encryption at rest and in transit is essential to protecting sensitive financial data and is a hard requirement under PCI DSS. This is among the highest-priority remediation items given the current exposure.

**3. Intrusion Detection System (IDS)**  
There is no IDS currently deployed. Installing one will allow the IT team to detect suspicious activity, unauthorized access attempts, and potential intrusions in real time — well before they escalate into a full breach. Combined with the existing firewall, this would significantly strengthen network-layer defenses.

**4. Disaster Recovery Plans & Data Backups**  
No disaster recovery plan exists and there are no backups of critical data. A ransomware attack, hardware failure, or physical disaster could cause permanent data loss and halt business operations. The team should develop a formal disaster recovery plan and establish a regular, tested backup schedule for all critical systems and data.

---

### 🟡 High Priority — Address in the Near Term

**5. Password Policy Enforcement & Centralized Password Management**  
While a password policy exists, its complexity requirements fall below current minimum standards (e.g., no enforcement of minimum length, mixed characters, or special symbols). There is also no centralized password management system, which increases both security risk and IT support burden. Adopting a password manager that enforces policy requirements will reduce credential-based attack vectors and improve productivity.

**6. Legacy System Monitoring Schedule**  
Legacy systems are monitored informally with no defined schedule and no documented intervention procedures. A formal maintenance calendar and clear escalation protocols should be established to ensure consistent oversight and reduce the risk of undetected failures or vulnerabilities in end-of-life systems.

---

### 🟢 Compliance Gaps to Address

**7. PCI DSS Compliance**  
Botium Toys is currently non-compliant across all four assessed PCI DSS best practices. The root causes are: unrestricted employee access to cardholder data, no encryption for card transactions, no secure storage environment, and no adequate password management. Resolving items 1, 2, and 5 above will directly close these gaps and reduce the risk of regulatory fines and card network penalties.

**8. GDPR Compliance**  
The 72-hour EU breach notification plan is in place and privacy policies are actively enforced — these are strong positives. However, EU customer data is not sufficiently secured due to missing encryption and overly broad employee access. These gaps must be closed to bring Botium Toys into full GDPR compliance and avoid potential fines.

**9. SOC Type 1 & Type 2 Compliance**  
User access policies are not yet established, and the confidentiality of PII/SPII cannot currently be guaranteed. Implementing least privilege (item 1) and encryption (item 2) will resolve the majority of outstanding SOC compliance gaps. Data integrity controls are already functioning well and should be maintained.

---

### ✅ Controls Already in Place — Maintain and Monitor

The following controls are functioning effectively and should continue to be maintained and routinely reviewed:

- Firewall with a defined and enforced ruleset
- Antivirus software, actively monitored by the IT department
- Physical locks across all office, storefront, and warehouse locations
- CCTV surveillance system
- Fire detection and prevention systems
- Data integrity controls
- 72-hour EU customer breach notification plan
- Enforced privacy policies, procedures, and processes

---

*This audit was completed as part of the Google Cybersecurity Certificate program. All scenarios and company details are fictional and used for educational purposes.*
