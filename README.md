# Third-Party Vendor Risk Assessment Lab

## Overview
This project demonstrates a basic third-party vendor risk assessment using Governance, Risk, and Compliance (GRC) principles. Organizations often rely on outside vendors for software, cloud services, payment processing, and other business operations, which introduces security and compliance risk.

The purpose of this lab is to evaluate a hypothetical vendor, identify potential risks, and recommend security controls to reduce third-party risk.

---

## Scenario
A company is considering using a third-party cloud vendor to store customer records and support internal business operations. Before onboarding the vendor, the organization wants to assess the vendor's security posture and identify any risks related to confidentiality, integrity, and availability.

---

## Vendor Description

Vendor Name: SecureData Cloud Services  
Service Provided: Cloud-based customer data storage and processing  
Data Handled: Customer names, email addresses, account records  
Business Criticality: High

---

## Risk Identification

Potential risks associated with the vendor include:

- Unauthorized access to customer data
- Data breaches due to weak access controls
- Service outages affecting business operations
- Lack of compliance with security standards
- Poor incident response procedures

---

## Security Assessment Questions

Typical vendor risk assessment questions include:

1. Does the vendor require multi-factor authentication (MFA)?
2. Is data encrypted in transit and at rest?
3. Does the vendor maintain logging and monitoring?
4. Does the vendor have an incident response plan?
5. Has the vendor completed a SOC 2 audit or similar assessment?
6. Does the vendor follow a recognized security framework?
7. Are backups performed regularly?
8. Does the vendor implement least-privilege access?

---

## Identified Weaknesses

During the assessment, the following weaknesses were identified:

- MFA is not enforced for administrative accounts
- No recent SOC 2 report available
- Limited documentation of incident response procedures
- Backup testing procedures are unclear

---

## Risk Assessment

Likelihood: Medium  
Impact: High  

Risk Level: High

Reasoning:

Because the vendor stores sensitive customer data and supports business operations, weak security controls could lead to data exposure, compliance violations, or operational disruption.

---

## Risk Matrix

Risk levels are determined using likelihood and impact.

Impact

           Low     Medium     High
Low        Low      Low       Medium
Medium     Low     Medium      High
High      Medium     High     Critical

---

## Example Vendor Risk Register Entry

Vendor: SecureData Cloud Services  
Service: Cloud data storage  
Risk: Weak administrative access controls  
Likelihood: Medium  
Impact: High  
Risk Level: High  
Mitigation: Require MFA before onboarding vendor  
Owner: Security / Vendor Risk Team  
Status: Open

---

## Recommended Controls

- Require MFA for all privileged accounts
- Obtain a current SOC 2 report
- Document and review incident response procedures
- Verify encryption for data at rest and in transit
- Validate backup and recovery testing
- Implement least-privilege access controls
- Include security requirements in vendor contracts

---

## Residual Risk

After recommended controls are implemented:

Likelihood: Low  
Impact: High  
Residual Risk: Medium

Explanation:

The recommended controls reduce the likelihood of compromise, but the impact remains high because sensitive customer data is involved.

---

## Skills Demonstrated

- Third-party vendor risk assessment
- Security control evaluation
- Risk identification and mitigation
- Framework-based security thinking
- GRC documentation and analysis

---

## Conclusion

This lab demonstrates how organizations assess the security posture of third-party vendors before onboarding them. Third-party risk assessments help reduce the likelihood of data breaches and compliance failures by identifying security gaps early and requiring remediation before sensitive data is shared.
