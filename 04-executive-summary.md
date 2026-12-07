# Executive Summary: 2026 Information Security Risk Assessment

**Comps & Robbers Inc.** · December 7, 2026 · Prepared by the Head of Security and Compliance

## The short version

We assessed 11 risks to the platform, the data our lender customers trust us with, and the valuation model they rely on. **None are Critical after today's controls. Six are High and need action within 30 days.** Five of those six are about someone getting into data they should not reach, through a stolen login, a misconfiguration, a code flaw or a leaked secret. The sixth is about our valuation model treating some neighborhoods unfairly.

## Where we stand

| Rating | Before controls | After today's controls |
|---|---|---|
| Critical | 2 | 0 |
| High | 7 | 6 |
| Medium | 2 | 5 |
| Low | 0 | 0 |

## The six High risks

| ID | Risk | Score | Fix | Due |
|---|---|---|---|---|
| R-01 | Phished staff login exposes borrower emails | 16 | Phishing-resistant MFA for admins, block unmanaged devices | Jan 6, 2027 |
| R-02 | Lender accounts taken over with reused passwords | 12 | Require MFA for lender administrators, block breached passwords | Jan 6, 2027 |
| R-04 | Appraisal reports exposed by misconfigured storage | 10 | Policy that blocks public storage, private endpoints | Jan 6, 2027 |
| R-05 | One lender sees another lender's orders | 10 | Automated tenant isolation tests | Jan 6, 2027 |
| R-09 | Secret leaked in code exposes the database | 10 | Move secrets to Key Vault, rotate credentials | Jan 6, 2027 |
| R-11 | Valuation model undervalues homes in some neighborhoods | 16 | Monthly accuracy and bias testing, a challenger model, human sign-off on every model version | Jan 6, 2027 |

R-11 is our first AI risk. Today we catch bad values only after they happen, through appraisals and disputes. The fix tests the model before its values reach lenders, and is expected to bring the risk down to Medium.

## Decision made today

**R-08, an Azure regional outage, is formally accepted** until June 7, 2027. A second region would roughly double hosting costs, while backups in a second region already protect our data. The full acceptance, its compensating controls and its sign-off are in the risk acceptance document.

## Regulations

- **GLBA applies.** We handle borrowers' personal information for lenders, and our contracts require us to protect it. Most of the High risks connect directly to this.
- **California's breach notification law applies** to any exposure involving California residents.
- **CCPA does not apply today** because GLBA-covered data is largely exempt and we are below its thresholds. We review this every year as we grow.
- **GDPR does not apply.** We have no EU customers or EU residents' data.

## What we need from leadership

1. **Approve the 30-day plan** for the six High risks. Most of the work uses tools we already pay for in Azure and Microsoft 365.
2. **Support requiring MFA for lender administrators.** Some customers may push back, and Customer Success will need talking points.
3. **Budget for the March restore test** of the accepted R-08 risk.

The full register, scoring method and asset list are in this repository.
