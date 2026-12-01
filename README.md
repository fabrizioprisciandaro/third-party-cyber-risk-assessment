# Third-Party Cyber Risk Assessment

**GRC Portfolio Project | Intermediate Level**

> A practical Third-Party Risk Management (TPRM) case study aligned with ISO/IEC 27001:2022 and NIST Cybersecurity Framework (CSF) 2.0.

---

## 1. Project Overview

This project demonstrates a structured Third-Party Cyber Risk Assessment process for a fictional mid-sized Italian e-commerce company.

The objective is to identify, assess and manage cybersecurity risks arising from third-party relationships, outsourced services, supplier access, cloud environments and external data processing.

The assessment combines risk-based supplier due diligence, security control evaluation, inherent and residual risk scoring, framework mapping and remediation planning.

## 2. Business Context and Scope

The assessment covers five fictional third-party suppliers operating across different business functions.

### Assessment Reference Date

**Assessment reference date: 18 October 2026.**

All risk assessments, remediation statuses, supplier review dates and treatment deadlines are presented as part of a fictional point-in-time scenario and should be interpreted relative to this reference date.

| Supplier Category | Service |
|---|---|
| Cloud Provider | Cloud hosting, database management and backups |
| Payment Provider | Payment gateway and transaction processing |
| HR SaaS Provider | HR and payroll management |
| IT Support Provider | Remote IT support and endpoint management |
| Marketing Provider | Marketing automation and campaign analytics |

The assessment considers:
- Supplier criticality and business dependency.
- Data sensitivity and processing activities.
- Third-party access and privileges.
- Security controls and supporting evidence.
- Operational resilience and incident management.
- Data protection and supplier lifecycle risks.

## 3. Assessment Methodology

The assessment follows a structured risk management workflow:

1. Third-party identification and classification.
2. Risk-based supplier due diligence.
3. Cybersecurity risk identification and scenario definition.
4. Inherent risk assessment.
5. Security control evaluation and evidence review.
6. Residual risk assessment.
7. Risk treatment planning and ownership assignment.
8. Periodic monitoring and reassessment.

## 4. Risk Assessment Model

A 5x5 risk matrix is used to evaluate likelihood and impact.

**Risk Score = Likelihood × Impact**

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–15 | High |
| 16–25 | Critical |

The methodology distinguishes between:

- **Inherent Risk:** Exposure before considering security controls.
- **Residual Risk:** Remaining exposure after considering implemented and evidenced controls.

Risk treatment decisions are based on residual risk, organisational risk appetite and assigned ownership.

## 5. Third-Party Risk Assessment Results

The case study includes:

| Assessment Metric | Result |
|---|---:|
| Third-party suppliers assessed | 5 |
| Cyber risk scenarios identified | 6 |
| Risk treatment actions defined | 6 |
| Reference frameworks | 2 |

The identified risks cover privileged access compromise, backup and recovery weaknesses, payment API security, HR data exposure, supplier incident notification and third-party data management.

## 6. Security Controls and Framework Mapping

The assessment uses two complementary cybersecurity frameworks.

### ISO/IEC 27001:2022

Indicative Annex A control references include:

- A.5.15 – Access control
- A.5.18 – Access rights
- A.5.19 – Information security in supplier relationships
- A.5.20 – Addressing information security within supplier agreements
- A.5.21 – Managing information security in the ICT supply chain
- A.5.22 – Monitoring, review and change management of supplier services
- A.5.23 – Information security for use of cloud services
- A.5.34 – Privacy and protection of PII

### NIST Cybersecurity Framework 2.0

Relevant categories and outcomes include:

- GV.SC – Cybersecurity Supply Chain Risk Management
- ID.RA – Risk Assessment
- ID.AM – Asset Management
- PR.AA – Identity Management, Authentication and Access Control
- PR.DS – Data Security
- DE.AE – Adverse Event Analysis
- RS.MA – Incident Management
- RC.RP – Incident Recovery Plan Execution

Mappings are indicative and based on control and outcome intent, not one-to-one equivalence.

## 7. Risk Treatment and Remediation

The project includes a structured treatment plan with six remediation actions addressing the identified risk scenarios.

Each action includes:
- Risk reference and remediation objective.
- Priority and target completion date.
- Assigned action owner.
- Required acceptance evidence.
- Status and dependencies.

Treatment strategies focus on privileged access management, backup resilience, API security, supplier incident response, HR SaaS security and third-party data governance.

## 8. Project Deliverables

### Operational Register

| Deliverable | Description |
|---|---|
| [Third-Party & Cyber Risk Register – Enhanced v2](registers/Third_Party_Cyber_Risk_Assessment_Register_Enhanced_v2.xlsx) | **Final operational workbook** integrating supplier inventory, cyber risk assessment, automated risk scoring, risk treatment planning, evidence traceability and validated framework mapping. |

**Recommended version:** Enhanced v2.

### Assessment Documentation

| Deliverable | Description |
|---|---|
| [Assessment Methodology and Treatment Plan – PDF](docs/Third_Party_Cyber_Risk_Assessment_Methodology_and_Treatment_Plan.pdf) | Documents the assessment methodology, risk scoring model, supplier due diligence approach, security control evaluation and risk treatment process. |
| [Assessment Methodology and Treatment Plan – DOCX](docs/Third_Party_Cyber_Risk_Assessment_Methodology_and_Treatment_Plan.docx) | Editable version of the assessment methodology and treatment plan. |
| [Risk Assessment Rationale – Enhanced v2](docs/Third_Party_Cyber_Risk_Assessment_Rationale_v2.docx) | Provides scenario-level rationale for risk scoring, control effectiveness, supporting evidence, residual risk evaluation and treatment decisions. |

### Previous Versions

Previous workbook versions are retained in the repository for reference and comparison. **Enhanced v2 represents the consolidated and recommended version** for reviewing the assessment results and operational registers.

### Operational Registers

| Deliverable | Description |
|---|---|
| [Third-Party & Cyber Risk Register – Enhanced XLSX](registers/Third_Party_Cyber_Risk_Assessment_Register_Enhanced.xlsx) | Enhanced operational workbook featuring automated risk scoring, supplier inventory, evidence traceability, framework mapping and risk treatment plan |
| [Original Risk Register – XLSX](registers/Third_Party_Cyber_Risk_Assessment_Register.xlsx) | Original version retained for reference and comparison |

## 9. Key Competencies Demonstrated

- Third-Party Risk Management (TPRM)
- Cyber Risk Assessment
- Supplier Security Due Diligence
- Security Governance
- Risk Identification and Prioritisation
- Inherent and Residual Risk Assessment
- Security Controls Assessment
- Risk Treatment and Remediation Planning
- ISO/IEC 27001:2022
- NIST CSF 2.0
- GRC Documentation and Reporting

## 10. Disclaimer

This repository contains a fictional portfolio case study developed for educational and professional demonstration purposes.

All supplier names, assessment data, evidence references, findings, risk scores and remediation scenarios are simulated.

This project does not represent an actual security audit, independent assurance engagement or certification assessment.
