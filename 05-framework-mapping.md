# Framework Mapping

Each risk in the register mapped to the frameworks and laws a lender, auditor or regulator might use to evaluate Comps & Robbers. The mapping shows which controls would treat each risk, so one fix can count toward several frameworks at once.

Mappings are at the category or control level and reflect my judgment. In a real program they would be checked against each framework's official text.

## How the frameworks fit together

| Framework | What it is | How it is used here |
|---|---|---|
| **NIST CSF 2.0** | Outcomes a security program should achieve | Category for each risk, such as PR.AA for identity and access |
| **NIST SP 800-53** | A catalog of security and privacy controls | Control for each treatment, such as IA-2 for multi-factor authentication |
| **NIST AI RMF** | NIST's voluntary framework for managing AI risk, built on four functions: govern, map, measure, manage | Applies to the automated valuation model. See the AI section at the end. |
| **ISO 27001 and 27002** | A certifiable security management system. 27002 is the guidance for 27001's Annex A controls. | Annex A control for each risk, 2022 edition |
| **ISO 42001** | A management system for AI | Applies to the automated valuation model. R-11 covers it. See the AI section at the end. |
| **SOC 2** | Trust Services Criteria customers ask vendors to meet | Common Criteria, plus Availability for the outage risk |
| **GLBA** | Federal law protecting consumers' financial information | Safeguards Rule elements in 16 CFR 314.4 |
| **CCPA and CPRA** | California privacy law. CPRA amended CCPA in 2020. | Not currently applicable. See the methodology. Shown for when it applies. |
| **GDPR** | EU privacy law | Not applicable. Shown for reference only. |

## Summary matrix

| Risk | NIST CSF 2.0 | NIST SP 800-53 | ISO 27001 Annex A | SOC 2 | GLBA 314.4 |
|---|---|---|---|---|---|
| R-01 Phished staff login | PR.AA, PR.AT, DE.CM | IA-2(1), IA-2(2), AT-2(3), AC-2 | A.5.17, A.6.3, A.8.5 | CC6.1, CC2.2 | (c)(5), (e) |
| R-02 Customer account takeover | PR.AA | IA-2, IA-5(1), AC-7 | A.5.17, A.8.5 | CC6.1, CC6.6 | (c)(1), (c)(5) |
| R-03 Ransomware | PR.PS, PR.DS, RC.RP | SI-3, CP-9, CP-10 | A.8.7, A.8.13 | CC6.8, CC7.2, A1.2 | (c)(8), (h) |
| R-04 Public storage | PR.DS, PR.PS | CM-6, AC-3, SC-28 | A.8.9, A.8.3 | CC6.1, CC7.1 | (c)(1), (c)(3) |
| R-05 Cross-customer data leak | PR.AA, PR.PS | AC-3, AC-4, SA-11 | A.8.3, A.8.26, A.8.29 | CC6.1, CC8.1 | (c)(1), (c)(4), (d)(2) |
| R-06 Email vendor breach | GV.SC | SA-9, SR-6 | A.5.19, A.5.20, A.5.22 | CC9.2 | (f) |
| R-07 Leaver keeps access | PR.AA | AC-2(3), PS-4 | A.5.18, A.6.5 | CC6.2, CC6.3 | (c)(1) |
| R-08 Azure outage | PR.IR, RC.RP | CP-7, CP-9, CP-10 | A.5.30, A.8.14 | A1.2, A1.3, CC9.1 | Not a data protection risk |
| R-09 Secret in code | PR.PS, PR.AA | IA-5(7), SA-11, CM-3 | A.5.17, A.8.4, A.8.25 | CC6.1, CC8.1 | (c)(4), (c)(7) |
| R-10 Fraudulent appraiser | GV.SC, PR.AA | IA-12, SR-6 | A.5.16, A.5.19 | CC9.2 | (f) |
| R-11 Biased valuation model | GV.RM, ID.RA | RA-3, CA-7, CM-3 | A.8.32 | CC3.2, CC4.1, CC8.1 | Not a data protection risk |

## Privacy laws

| Risk | CCPA and CPRA, if it applied | GDPR, if it applied |
|---|---|---|
| R-01, R-03, R-04, R-05, R-09 | Reasonable security duty and the private right of action for data breaches | Art. 32 security of processing, Art. 33 and 34 breach notification |
| R-02, R-07 | Reasonable security duty | Art. 32 |
| R-06, R-10 | Service provider contract requirements | Art. 28 processors |
| R-08 | Not a privacy risk | Art. 32 availability and resilience |

Today, California's breach notification law is the state law that applies to R-01, R-03, R-04, R-05 and R-09, regardless of CCPA.

## Treatments that count toward many frameworks

| Treatment | Risks | Counts toward |
|---|---|---|
| Phishing-resistant MFA and required MFA for lender admins | R-01, R-02 | CSF PR.AA, 800-53 IA-2, ISO A.8.5, SOC 2 CC6.1, GLBA (c)(5) |
| Azure Policy blocking public storage | R-04 | CSF PR.DS, 800-53 CM-6, ISO A.8.9, SOC 2 CC7.1, GLBA (c)(1) |
| Secrets in Key Vault with managed identities | R-09 | CSF PR.PS, 800-53 IA-5(7), ISO A.5.17, SOC 2 CC6.1, GLBA (c)(4) |
| Automated deprovisioning and quarterly access review | R-07 | CSF PR.AA, 800-53 AC-2(3), ISO A.5.18, SOC 2 CC6.3, GLBA (c)(1) |

This is why mapping matters. Each fix is built once and shown to every framework that asks for it.

## AI risk under the NIST AI RMF and ISO 42001

The platform's automated valuation model estimates property values, which makes it an AI system. Mapping the first 10 risks showed that none of them covered it, so **R-11 was added** to close that gap.

| R-11 treatment | NIST AI RMF function | ISO 42001 Annex A area |
|---|---|---|
| Owner, independent reviewer and sign-off on every model version | Govern | AI roles and responsibilities, AI system life cycle |
| Identifying which neighborhoods and borrowers a biased value could harm | Map | AI system impact assessment |
| Monthly accuracy and bias testing, challenger model comparison | Measure | AI system life cycle: verification and monitoring |
| Retraining on current data, versioning, acting on test results | Manage | Data for AI systems, AI system life cycle |

R-11 also raises fair lending questions, since biased values can hurt borrowers in specific neighborhoods. Lenders would expect Comps & Robbers to show this testing during vendor reviews.
