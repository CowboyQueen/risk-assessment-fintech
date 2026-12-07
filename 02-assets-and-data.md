# Assets and Data

The assets in scope for this assessment, ranked by how much harm their loss or exposure would cause. Criticality uses the impact scale in the methodology.

## Systems

| Asset | What it does | Data it holds | Criticality |
|---|---|---|---|
| Customer portal | Where lenders order valuations and appraisals, and download reports | Borrower names, loan numbers, property addresses, appraisal reports | 5 Severe |
| Azure SQL Database | The platform's main database | Borrower, order, appraiser and login data | 5 Severe |
| Azure Blob Storage | Stores appraisal report files | Appraisal reports | 5 Severe |
| GitHub and GitHub Actions | Source code and deployment pipeline | Code and configuration. A leaked secret here can reach the database. | 4 Major |
| Microsoft Entra ID | Staff identity and sign-in for every internal system | Staff accounts and access rights | 4 Major |
| Microsoft 365 | Email, Teams, SharePoint, OneDrive | Customer correspondence, internal documents | 4 Major |
| Appraiser onboarding | Adds appraisers to the network | Appraiser identity and license numbers | 3 Moderate |
| Staff laptops | Daily work for all 40 employees | Local copies of documents and email | 3 Moderate |
| Email delivery service | Sends order notifications | Names, email addresses, order numbers | 3 Moderate |
| Azure App Service | Runs the platform | No stored data, but required for availability | 3 Moderate |

## Data types

| Data type | Sensitivity | Why |
|---|---|---|
| Borrower names, contact details and loan numbers | Restricted | Nonpublic personal information protected under GLBA |
| Appraisal reports | Restricted | Combine borrower identity, property details and value |
| Customer and appraiser credentials | Restricted | Give access to everything above |
| Appraiser identity and license numbers | Confidential | Personal information about the appraiser network |
| Employee records | Confidential | Personal information about staff |
| Licensed property and sales data | Confidential | Licensed from a provider, contract limits how it is shared |
| Marketing website content | Public | Meant for anyone |

## Not held

Social Security numbers, bank account numbers and credit reports are deliberately kept out of the platform. See the company profile.
