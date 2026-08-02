# Mock Eligibility Portal — Prior Authorization Demo

A single-page mock of a payer core administration system ("HealthRules Payer", screen ELG-0210 — Member Eligibility & Benefits Inquiry).

It exists to give a UiPath RPA automation a stable, publicly reachable browser target for a Prior Authorization demo. There is no backend: the member records live in a JavaScript object in the page.

## Live page

https://tamanish.github.io/priorauth-eligibility-portal/

## How to use it

Enter a member ID and press **Search** (or Enter). Any unrecognised ID shows the not-found panel.

| Member ID | Member | Plan | Network |
|---|---|---|---|
| `PA-DEMO-1001` | Maria Alvarez | Horizon Select PPO | In-Network |
| `PA-DEMO-1002` | James Whitfield | Horizon Value HMO | In-Network |
| `PA-DEMO-1003` | Dana Kim | Horizon Select PPO | In-Network |
| `PA-DEMO-1004` | Robert Chen | Horizon Value HMO | In-Network |
| `PA-DEMO-1005` | Angela Brooks | Horizon Select PPO | Out-of-Network |
| `PA-DEMO-1006` | Thomas Nguyen | Horizon Select PPO | In-Network |

## Element IDs for automation

Selectors are stable and are the contract between this page and the automation — don't rename them.

**Input** — `memberId`, `searchBtn`, `clearBtn`

**Inquiry status** (`inquiryStatus`) — always visible, always updated: `READY` before any search, `RECORD FOUND` or `NO RECORD FOUND` after one. This is the element automation should branch on. The result/not-found panels use `display:none`, which UI automation does not reliably see as hidden, so panel visibility is NOT a dependable signal. Every search also resets the 13 result cells to `—` first, so a prior member's values can never be read as the current one's.

**Result panel** (`resultPanel`) — `eligibilityStatus`, `memberName`, `planName`, `productLine`, `groupNumber`, `networkStatus`, `priorAuthRequired`, `benefitCovered`, `deductibleRemaining`, `coinsurancePercent`, `outOfPocketRemaining`, `benefitRiders`, `coverageEffectiveDate`

**Not-found panel** (`notFoundPanel`) — `notFoundMessage`

Both panels are `display: none` until a search runs, so the automation can branch on which one becomes visible.

## Disclaimer

HealthRules Payer is a fictional system. Every member, provider, plan, group number, and benefit figure shown is invented for demonstration purposes. Nothing here is real patient or coverage data, and it must not be used for clinical or coverage decisions.
