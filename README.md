# Diva Protocol research

**Marko Zelman · Mechanism design and tokenomics for Diva Foundation · 2024**

Two operators post the same collateral. One gets three times as many validator assignments as the other. Should that operator earn three times as much?

Diva needed operators ready to take on new Ethereum stake. Paying only for active work gives operators a reason to compete for assignments. Paying for spare capacity gives them a reason to provide it, but also lets a new operator claim a share of rewards before doing much work.

[**Start with the worked example**](READING-GUIDE.md#operator-rewards) or [read the original rewards analysis](system-design/Diva%20rewards%20allocation%20v3.md).

## Decisions informed by the research

Marko Zelman confirmed both decisions on December 21, 2026. The supporting documents below are the latest versions in the 2024 archive.

### Operator assignments

Diva implemented Marko's recommendation to allocate validator key shares to operators based on how much each operator staked.

- [Maximum share calculation v2](system-design/Diva%20max%20share%20calculation%20v2.md#getting-max-shares-at-given-collateral) derives the maximum number of shares an operator's collateral can support.
- [Share distribution analysis v3](system-design/Diva%20share%20distribution%20analysis%20v3.md#definitions) distinguishes shares already assigned to validators from capacity available for future assignments.
- [Key share pricing v2](system-design/Diva%20keyshare%20price%20analysis%20v2.md) and [parameter K analysis v2](system-design/Diva%20setting%20variable%20K%20value%20analysis%20v2.md) examine how the collateral required for each additional share affects small and large operators.

### Operator collateral

Based on Marko's analysis, Diva dropped the proposal to use the DIVA token as additional operator collateral.

- [Collateral analysis v5](system-design/Diva%20collateral%20analysis%20v5.md#takeaway---using-diva-token-as-additional-collateral-is-not-recommended) gives the recommendation. The [valuation comparison](system-design/Diva%20collateral%20analysis%20v5.md#analyzing-collateral--fdv-across-projects) examines the evidence from other staking protocols.
- [Tokenomics mechanisms analysis](tokenomics/Diva%20tokenomics%20mechanisms%20analysis.md#diva-as-an-operator-collateral) examines why operators and token holders might have different incentives.
- [Model workbook v5](diva_analysis_v5.xlsx) contains eight scenarios for the value of locked DIVA in ether. See cells `Q3:Q10` on the **DIVA collateral analysis** sheet.

## Research questions

| Question | Original work |
| --- | --- |
| When does it pay to chase validator assignments? | [Operator rewards and incentives](system-design/Diva%20rewards%20allocation%20v3.md) |
| What would the DIVA locked as collateral be worth in ether? | [Collateral analysis](system-design/Diva%20collateral%20analysis%20v5.md) · [Model workbook](diva_analysis_v5.xlsx) |
| Who chooses the operators, the services they run and the capital that backs them? | [Restaking design proposal](restaking/Diva%20restaking%20protocol%20system%20overview.md) |

The rewards study proposes paying operators for the capacity their collateral supports. That removes the incentive to chase assignments, but each new unit of eligible capacity dilutes a fixed reward pool. The collateral study found too little evidence to conclude that locking more tokens raises a project's valuation.

The [reading guide](READING-GUIDE.md) walks through the calculations and the assumptions behind these conclusions.

## Research history

The [June 10, 2024 snapshot](https://github.com/markoinether/diva-system-design-analysis/tree/7a52611ae18f8307e6aed32c36fdb597ef68b908) preserves 59 commits beginning January 26, 2024. The drafts, spreadsheets and design proposals document the research as it developed.

This introduction and the reading guide were added in December 2026. The [revision timeline](READING-GUIDE.md#revision-timeline) links to the original changes, including the February revisions to the rewards model.
