# Company Profile: Comps & Robbers Inc.

*Comps & Robbers is fictional. The risks are not.*

## What the company does

Comps & Robbers is a cloud platform for lenders and credit unions. It does two things.

- **Automated valuations:** estimates a property's value from comparable sales, which appraisers call "comps," and public property records
- **Appraisal management:** routes appraisal orders from lenders to licensed appraisers, tracks each order, and delivers the finished appraisal report back to the lender

## At a glance

| | |
|---|---|
| **Employees** | 40, fully remote, all in the United States |
| **Customers** | About 120 US lenders and credit unions, including several in California |
| **Appraiser network** | About 1,800 independent licensed appraisers |
| **Annual revenue** | About $9 million |
| **Founded** | 2019 |

## Teams

| Team | People | Leader |
|---|---|---|
| Engineering | 16 | Chief Technology Officer |
| Customer Success and Support | 8 | VP of Customer Success |
| Sales and Marketing | 7 | VP of Sales |
| Security and Compliance | 2 | Head of Security and Compliance |
| Finance and Operations | 4 | Chief Operating Officer |
| People | 1 | Head of People |
| Executive | 2 | Chief Executive Officer, Chief Operating Officer |

## Technology

| Area | What they use |
|---|---|
| Cloud hosting | Microsoft Azure: App Service, Azure SQL Database, Blob Storage |
| Identity | Microsoft Entra ID with multi-factor authentication for staff |
| Productivity | Microsoft 365: Outlook, Teams, SharePoint, OneDrive |
| Endpoint and cloud security | Microsoft Defender for Endpoint and Defender for Cloud |
| Source code | GitHub, with deployments through GitHub Actions |
| Customer login | Username and password, with optional multi-factor authentication |

## Key third parties

| Vendor | What they provide | Data they receive |
|---|---|---|
| Microsoft | Cloud hosting, identity, email, security tools | All platform data |
| Property data provider | Licensed sales and property records | None from Comps & Robbers |
| Payment processor | Pays appraisers for completed orders | Appraiser names and bank details, entered by appraisers directly with the processor |
| Email delivery service | Order notifications to lenders and appraisers | Names, email addresses, order numbers |
| GitHub | Source code and deployment pipeline | Code and configuration, no customer data |

## Data the company holds

| Data | Whose | Where it lives |
|---|---|---|
| Borrower names and contact details | Lenders' borrowers | Azure SQL Database |
| Loan numbers | Lenders' borrowers | Azure SQL Database |
| Property addresses and details | Lenders' borrowers | Azure SQL Database |
| Appraisal reports | Lenders and borrowers | Azure Blob Storage |
| Appraiser identity and license numbers | Appraisers | Azure SQL Database |
| Comparable sales and property records | Licensed from the data provider | Azure SQL Database |
| Customer and appraiser login credentials | Users | Azure SQL Database, passwords stored as salted hashes |
| Employee records | Staff | Microsoft 365 and the payroll provider |

## Data the company does not hold

Comps & Robbers does not store Social Security numbers, bank account numbers or credit reports. Lenders keep that data in their own systems, and appraisers enter their bank details directly with the payment processor. This was a deliberate design choice to keep the most sensitive financial data out of the platform.
