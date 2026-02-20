# UK Care Home Cyber Information Risk Portfolio Project
## i. Project Summary

This project simulates an enterprise-level cyber and information risk assessment for a UK residential care home. The organisation processes sensitive personal and health data and must comply with:

- UK GDPR

- Data Protection Act 2018

- CQC regulatory expectations

- NHS Data Security Protection Toolkit (where applicable)

## ii Objectives

- Conduct structured asset identification

- Perform threat modelling

- Assess Confidentiality, Integrity, Availability (CIA) impacts

- Prioritise mitigation strategies

- Deliver executive summary and remediation roadmap
  
## 1.0 Organisation Profile (Simulated)

- Sector: Residential Care Home

- Location: United Kingdom

- Employees: 45

- Residents: 60

- IT Support: Outsourced Managed Service Provider (MSP)

- Core Systems: Cloud-based care management system, Medication administration software, Payroll system, On-prem file server, CCTV system, Microsoft 365

## 1.1 Key Risk Consideration

The organisation processes special category health data, increasing regulatory and reputational exposure

## 2.0 Asset Identification
Asset identification was conducted through:

- Interviews with management

- Review of system inventory

- Process walkthroughs

- Data flow mapping
  
# 2.1 Identified Critical Assets

  | Asset ID | Asset                    | Type           | Owner        | Classification |
| -------- | ------------------------ | -------------- | ------------ | -------------- |
| A1       | Resident Medical Records | Digital        | Care Manager | Restricted     |
| A2       | Medication System        | SaaS           | Operations   | Restricted     |
| A3       | Payroll System           | Cloud          | HR           | Confidential   |
| A4       | Staff HR Files           | Digital        | HR           | Confidential   |
| A5       | On-Prem File Server      | Infrastructure | MSP          | Confidential   |
| A6       | CCTV System              | Physical/IT    | Facilities   | Internal       |
| A7       | Microsoft 365            | SaaS           | MSP          | Confidential   |

**Assets were classified based on sensitivity and operational dependency.**

## 3️.0 Threat Modelling

| Asset             | Threat              | Vulnerability            |
| ----------------- | ------------------- | ------------------------ |
| Resident Records  | Ransomware          | No offline backup        |
| Payroll           | Phishing            | No MFA                   |
| File Server       | Hardware failure    | No redundancy            |
| CCTV              | Unauthorised access | Default credentials      |
| Medication System | SaaS outage         | No formal SLA monitoring |

## 4.0 CIA Impact Analysis
Each asset was evaluated across:

- Confidentiality
- Integrity
- Availability

## 4.1 Scoring Scale
- 1 = Low
- 3 = Moderate
- 5 = Severe
## 4.2 CIA Assessment Example
| Asset             | Confidentiality | Integrity | Availability | Overall Impact |
| ----------------- | --------------- | --------- | ------------ | -------------- |
| Resident Records  | 5               | 5         | 5            | Critical       |
| Medication System | 5               | 5         | 5            | Critical       |
| Payroll           | 4               | 4         | 3            | High           |
| CCTV              | 3               | 2         | 3            | Medium         |

## 5.0 Key Insight

Medical and safeguarding records represent critical enterprise risk exposure due to:

- ICO regulatory penalties

- Safeguarding implications

- Operational disruption

- Reputational damage
## 6.0 Risk Register
Likelihood × Impact methodology (1–5 scale)
| Risk ID | Asset             | Risk                | Likelihood | Impact | Score | Level  | Owner      |
| ------- | ----------------- | ------------------- | ---------- | ------ | ----- | ------ | ---------- |
| R1      | Resident Records  | Ransomware          | 4          | 5      | 20    | High   | MSP        |
| R2      | M365              | Phishing compromise | 4          | 4      | 16    | High   | MSP        |
| R3      | File Server       | Hardware failure    | 3          | 4      | 12    | Medium | MSP        |
| R4      | Payroll           | Credential theft    | 3          | 4      | 12    | Medium | HR         |
| R5      | Medication System | SaaS outage         | 2          | 5      | 10    | Medium | Operations |
| R6      | CCTV              | Default credentials | 3          | 3      | 9     | Medium | Facilities |
| R7      | HR Files          | Insider misuse      | 2          | 4      | 8     | Low    | HR         |

## 6.1 Risk Summary

- High Risks: 2
- Medium Risks: 4
- Low Risks: 1
  
## 7.0 Executive Summary
## 7.1 Overall Risk Posture: Moderate to High

The care home’s risk exposure is elevated due to:

- High-value health data
- Limited in-house IT capability
- Informal governance structure
- Reliance on third-party service providers

## 7.2 Top Enterprise Risks

- Ransomware affecting medical records
- Phishing compromising Microsoft 365 accounts
- Insufficient backup and recovery testing

## 7.3 Potential Business Impact

- ICO fines under UK GDPR
- Service disruption affecting vulnerable residents
- CQC intervention
- Legal claims and reputational damage
## 8.0 Remediation Roadmap
## Immediate (0–3 Months)
- Implement MFA across Microsoft 365
- Establish daily automated backups with offline copy
- Deploy endpoint detection & response
- Remove default credentials from CCTV systems

## Short-Term (3–6 Months)
- Develop Incident Response Plan
- Conduct phishing awareness training
- Implement quarterly access reviews
- Formalise supplier security oversight

## Medium-Term (6–12 Months)

- Develop Business Continuity Plan
- Conduct disaster recovery testing
- Implement formal risk governance framework
- Prepare for DSPT alignment
  
## Skills Demonstrated

- Enterprise risk assessment methodology
- Asset inventory and classification
- Threat modelling
- CIA analysis
- Risk scoring & prioritisation
- Executive-level reporting
- Remediation planning
- UK healthcare regulatory awareness
