# Mock Eligibility Portal — Prior Authorization Demo

A single-page mock of a payer core administration system ("HealthRules Payer", screen ELG-0210 — Member Eligibility & Benefits Inquiry).

It exists to give a UiPath RPA automation a stable, publicly reachable browser target for a Prior Authorization demo. There is no backend: the member records live in a JavaScript object in the page.

## Live page

https://tamanish.github.io/priorauth-eligibility-portal/

## How to use it

Enter a member ID and press **Search** (or Enter). Any unrecognised ID shows the not-found panel.

There is one member record for every sample prior authorization form. Each payer's
form issues the same patient a different member ID, so five IDs resolve to the same
person and the same benefit design — only the group number changes. That is
deliberate: the automation reaches the same decision whichever payer's form it read.

### Complete forms — `PA-DEMO-1001` … `PA-DEMO-1030`

| Patient | Scenario | Plan | Network | Rider | Cigna | Humana | Kaiser | Elevance | UHC |
|---|---|---|---|---|---|---|---|---|---|
| Maria Alvarez | S1 knee, criteria met | Horizon Select PPO | In-Network | None | `1001` | `1007` | `1013` | `1019` | `1025` |
| Douglas Whitfield | S1 knee, insufficient therapy | Horizon Select PPO | **Out-of-Network** | None | `1002` | `1008` | `1014` | `1020` | `1026` |
| Angela Ferreira | S2 bariatric, 6 months supervised | Horizon Select PPO | In-Network | Bariatric Surgery | `1003` | `1009` | `1015` | `1021` | `1027` |
| Terrence Okafor | S2 bariatric, BMI below threshold | Horizon Value HMO | In-Network | Bariatric Surgery | `1004` | `1010` | `1016` | `1022` | `1028` |
| Victor Salinas | S3 MRI, red flag findings | Horizon Select PPO | In-Network | None | `1005` | `1011` | `1017` | `1023` | `1029` |
| Claire Bennington | S3 MRI, missing diagnosis code | Horizon Value HMO | In-Network | None | `1006` | `1012` | `1018` | `1024` | `1030` |

Prefix each with `PA-DEMO-`. The group number is `GRP-78` + the four-digit ID
(`PA-DEMO-1019` → `GRP-78019`), matching what that payer's form prints.

All six are **Active**, so eligibility itself never fails — the NEG scenarios are
denied on clinical criteria.

**Douglas Whitfield** is the out-of-network case, on all five of his IDs. He is
still `benefitCovered: Yes`, at the out-of-network cost share (40% coinsurance,
3000.00 deductible remaining), so the network status is something the automation
can observe and act on without becoming the reason his request is denied — that
is still the insufficient conservative therapy his scenario tests. He is on the
PPO rather than the HMO for the same reason: an HMO would not cover out-of-network
care at all, which would move the denial from clinical criteria to coverage.

He is the right patient to carry this flag because his form is fully populated —
it extracts cleanly and reaches this screen. Claire Bennington's S3-NEG form has a
blank ICD-10 code and fails validation earlier, so a network flag on her record
might never be read.

### Incomplete forms — `PA-DEMO-2001` … `PA-DEMO-2008`

All eight belong to **Rosalind Achebe** (Horizon Select PPO, Active, In-Network),
group `GRP-79` + the ID. They back the fixtures in `PriorAuth_Test_Forms_Incomplete`:

| Member ID | Form | Missing field |
|---|---|---|
| `PA-DEMO-2001` | Cigna | member ID |
| `PA-DEMO-2002` | Humana | member name |
| `PA-DEMO-2003` | Kaiser | date of birth |
| `PA-DEMO-2004` | Elevance | provider NPI |
| `PA-DEMO-2005` | UnitedHealthcare | CPT code |
| `PA-DEMO-2006` | Cigna | ICD code |
| `PA-DEMO-2007` | Humana | start date |
| `PA-DEMO-2008` | Kaiser | multiple fields |

`2001` and `2008` are the two forms whose member ID is itself missing, so nothing
can be extracted to look them up — the records exist only to keep the ID range
contiguous. Those two cases should escalate before ever reaching this screen.

## Element IDs for automation

Selectors are stable and are the contract between this page and the automation — don't rename them.

**Input** — `memberId`, `searchBtn`, `clearBtn`

**Inquiry status** (`inquiryStatus`) — always visible, always updated: `READY` before any search, `RECORD FOUND` or `NO RECORD FOUND` after one. This is the element automation should branch on. The result/not-found panels use `display:none`, which UI automation does not reliably see as hidden, so panel visibility is NOT a dependable signal. Every search also resets the 14 result cells to `—` first, so a prior member's values can never be read as the current one's.

**Result panel** (`resultPanel`) — `eligibilityStatus`, `memberName`, `dateOfBirth`, `planName`, `productLine`, `groupNumber`, `networkStatus`, `priorAuthRequired`, `benefitCovered`, `deductibleRemaining`, `coinsurancePercent`, `outOfPocketRemaining`, `benefitRiders`, `coverageEffectiveDate`

`dateOfBirth` is returned in `MM/DD/YYYY` regardless of how the source form printed it — the payer forms use five different date formats, so compare against a normalised value.

**Not-found panel** (`notFoundPanel`) — `notFoundMessage`

Both panels are `display: none` until a search runs, so the automation can branch on which one becomes visible.

## Disclaimer

HealthRules Payer is a fictional system. Every member, provider, plan, group number, and benefit figure shown is invented for demonstration purposes. Nothing here is real patient or coverage data, and it must not be used for clinical or coverage decisions.
