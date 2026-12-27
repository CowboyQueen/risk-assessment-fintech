# Risk Assessment Methodology

This document defines how Comps & Robbers identifies, scores and treats information security risk. It follows the structure of NIST SP 800-30 Rev. 1: identify assets, describe threat scenarios, then score likelihood and impact.

## Scope

- **In scope:** the valuation and appraisal management platform, the Azure environment that runs it, Microsoft 365, staff laptops, and the third parties listed in the company profile
- **Out of scope:** physical office security, since the company is fully remote
- **Owner of this process:** Head of Security and Compliance

## How a risk is written

Each risk is one scenario written as a sentence:

> **A threat** exploits **a weakness** in **an asset**, causing **an impact**.

Example: *An attacker uses a phished employee password to sign in to Microsoft 365 and read customer emails containing borrower information.*

## Likelihood

How likely the scenario is to happen in the next 12 months.

| Score | Rating | Meaning |
|---|---|---|
| 1 | Rare | Not expected in the next 5 years. No known attempts against the company or its peers. |
| 2 | Unlikely | Could happen once in 2 to 5 years. Seen in the industry, not at the company. |
| 3 | Possible | Could happen once in the next 1 to 2 years. Attempts have been seen. |
| 4 | Likely | Expected within the next 12 months. Attempts happen regularly. |
| 5 | Almost certain | Expected several times a year, or already happening. |

## Impact

Score each scenario on every row below and use the **highest** score.

| Score | Rating | Financial | Data exposed | Regulatory and contractual | Operations | Reputation |
|---|---|---|---|---|---|---|
| 1 | Minimal | Under $10K | No customer data | None | Under 1 hour down | None |
| 2 | Minor | $10K to $50K | Under 100 records | Minor contract issue | Up to 4 hours | One customer complains |
| 3 | Moderate | $50K to $250K | 100 to 10,000 records | Customer audit finding, breach notice to a few customers | Up to 1 business day | Several customers escalate |
| 4 | Major | $250K to $1M | 10,000 to 100,000 records | Regulator inquiry, breach notification required | Up to 3 business days | Customers leave, local press |
| 5 | Severe | Over $1M | Over 100,000 records | Enforcement action, loss of key contracts | Over 3 business days | National press, threat to the business |

The financial thresholds are set against annual revenue of about $9 million. A $1 million loss would be over 10 percent of revenue.

## Risk score

**Risk score = Likelihood × Impact**, from 1 to 25.

| Score | Rating |
|---|---|
| 1 to 4 | Low |
| 5 to 9 | Medium |
| 10 to 16 | High |
| 20 to 25 | Critical |

Each risk gets three scores.

- **Inherent risk:** the score with no controls in place
- **Residual risk:** the score with today's controls, which is the one used for decisions
- **Target risk:** the expected score once the treatment plan is finished. Most treatments lower likelihood. Impact only drops when the fix limits the damage, such as a tested restore. An accepted risk keeps its residual score as its target.

## Risk appetite

Comps & Robbers handles lenders' borrower data, so its appetite for data risk is low.

| Residual rating | What must happen | Who can accept it |
|---|---|---|
| Low | Accept and monitor | Risk owner |
| Medium | Treat within 90 days, or accept with a written rationale | Head of Security and Compliance |
| High | Treat within 30 days, or accept with compensating controls | Chief Executive Officer |
| Critical | Cannot be accepted. Treat immediately. | Not allowed |

## Treatment options

| Option | What it means |
|---|---|
| **Mitigate** | Add or improve controls to lower likelihood or impact |
| **Transfer** | Shift the financial impact, such as cyber insurance or contract terms |
| **Avoid** | Stop the activity that creates the risk |
| **Accept** | Keep the risk as it is, with a documented decision |

## Accepting a risk

A risk can only be accepted with a written acceptance that includes:

1. The risk and its residual score
2. Why treating it now is not reasonable
3. The compensating controls that limit it
4. The approver, at the level in the risk appetite table
5. A review date: no more than 6 months for High risks, 12 months for Medium

An acceptance expires on its review date. It is then renewed with fresh sign-off, or the risk is treated.

## Regulatory applicability

Part of each assessment is deciding which laws apply, and why. This is the current determination. In practice it would be confirmed with legal counsel.

| Law | Applies? | Why |
|---|---|---|
| **GLBA** | Yes, likely | The platform handles borrowers' nonpublic personal information on behalf of lenders. Lender contracts require Comps & Robbers to protect it to the standard of the GLBA Safeguards Rule. |
| **CCPA** | Not currently, monitored | Personal information collected under GLBA is largely exempt from CCPA. The remaining data, such as website visitors, does not reach CCPA's thresholds at the company's current size and revenue. Reviewed each year as the company grows. |
| **California breach notification law** | Yes | Applies to any business holding personal information of California residents, regardless of CCPA. |
| **GDPR** | No | There are no EU customers and no EU residents' data. It would apply if the company served EU lenders or monitored EU residents. |

## Review cycle

- **Full assessment:** once a year
- **Register review:** every quarter, by the Head of Security and Compliance with each risk owner
- **Triggered review:** after any security incident, major system change, new vendor handling customer data, or new regulation
