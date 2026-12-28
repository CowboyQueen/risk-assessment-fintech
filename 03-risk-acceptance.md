# Risk Acceptance: R-08 Azure regional outage

| | |
|---|---|
| **Risk ID** | R-08 |
| **Risk** | An Azure regional outage takes the platform down for more than one business day |
| **Risk owner** | Chief Technology Officer |
| **Inherent score** | 2 × 4 = 8, Medium |
| **Residual score** | 2 × 3 = 6, Medium |
| **Decision** | Accept |
| **Date accepted** | December 7, 2026 |
| **Review by** | June 7, 2027 |

## Why the risk is accepted instead of treated

Removing this risk would mean running the platform in a second Azure region with automatic failover. That would roughly double hosting costs and add ongoing engineering work to keep two regions in sync.

A full-region Azure outage lasting more than a day is rare. The likely cost of one, mainly service credits and a short pause in orders, is lower than the yearly cost of a second region at the company's current size. Lenders can also order appraisals through other channels during an outage, so borrowers are not stranded.

## Compensating controls

- **Zone-redundant hosting:** the platform already runs across multiple data centers inside the region, so the loss of one data center does not cause an outage
- **Geo-redundant backups:** database backups are copied to a second region automatically, so no data is lost even if the primary region is down
- **Restore runbook:** written steps to rebuild the platform in a second region from those backups. Target: back online within 3 business days.
- **Customer communication:** a status page and a prepared customer notice template
- **Contract terms:** customer contracts commit to 99.5 percent monthly availability, which allows for this kind of outage

## Conditions that end this acceptance early

This acceptance must be reviewed before its review date if any of these happen. A trigger only works if the risk owner hears about it, so each one names who finds out first and how it reaches the Chief Technology Officer.

| Trigger | Who hears first | How it reaches the CTO |
|---|---|---|
| The restore runbook test takes longer than 3 business days | Chief Technology Officer, who runs the test | Directly. The CTO owns the test |
| An Azure regional outage affects the platform | Engineering on-call | The incident review template asks "Does this affect an accepted risk?" and the CTO reopens R-08 if it does |
| A customer contract requires higher availability than 99.5 percent | VP of Sales | Contract review step: any availability promise above 99.5 percent needs CTO approval before signing |
| Annual revenue grows past $20 million, making a second region more affordable | Chief Operating Officer, who runs finance | The quarterly finance close includes a check of the $20 million threshold, and the COO tells the CTO when it's crossed |

Two of the four reach the risk owner on their own. The other two depend on people who never open the risk register, so they get a step in a process those people already follow.

Each step is read by someone who has never heard of R-08, so it says why it matters, not just who to call. This is the wording each one uses:

| Where the step lives | What it says |
|---|---|
| Contract review | Any uptime promise above 99.5 percent needs CTO approval before signing. Our platform runs in one Azure region and is built for 99.5 percent, so promising more could put us in breach of contract during a regional outage. |
| Quarterly finance close | If annual revenue passes $20 million, tell the CTO. We run in one Azure region to save money, and at $20 million a second region becomes affordable, so that decision needs another look. |
| Incident review template | Does this affect an accepted risk? Some risks were accepted on the bet that they were unlikely. If one just happened, the bet needs another look. |

## Actions while the risk is accepted

| Action | Owner | Due |
|---|---|---|
| Test the restore runbook in a second region | Chief Technology Officer | March 31, 2027 |
| Confirm geo-redundant backups are restorable | Chief Technology Officer | Every quarter |
| Add the accepted risk question to the incident review template | Chief Technology Officer | January 31, 2027 |
| Add CTO approval for availability promises above 99.5 percent to contract review | VP of Sales | January 31, 2027 |
| Add the $20 million revenue check to the quarterly finance close | Chief Operating Officer | January 31, 2027 |

## Sign-off

| Role | Decision | Date |
|---|---|---|
| Risk owner: Chief Technology Officer | Recommends acceptance | December 7, 2026 |
| Approver: Head of Security and Compliance | Accepts the risk | December 7, 2026 |

Under the risk appetite, a Medium residual risk can be accepted by the Head of Security and Compliance with a written rationale and a review date no more than 12 months out. This acceptance uses 6 months to match the first restore test.
