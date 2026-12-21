# Reading the Diva research

[Research overview](README.md) · [Operator rewards](#operator-rewards) · [Token collateral](#token-collateral) · [Restaking](#restaking) · [Revision timeline](#revision-timeline)

The [design notes](system-design/DIVA%20system%20design%20principles%20assumptions%20axioms.md#principles) ask a practical question. If operators act in their own economic interest, will they do what the protocol needs?

## Operator rewards

Diva's distributed validator technology (DVT) splits the work of running a validator among operators. In the [rewards model](system-design/Diva%20rewards%20allocation%20v3.md#shares), a **share** is part of a validator key. An active share already has an assignment. A potential share is one the operator's collateral can support, whether assigned or still available.

### Equal capacity, unequal assignments

This example was added for the guide. Suppose two operators can each support four shares. They have four active shares between them and a fixed pool of 100 reward units to split. Both have completed any waiting period.

| Operator | Potential shares | Active shares | Paid by active shares | Paid by potential shares |
| --- | ---: | ---: | ---: | ---: |
| A | 4 | 3 | 75 | 50 |
| B | 4 | 1 | 25 | 50 |

A handles three of the four active shares but provides only half the network's capacity. Moving one assignment from B to A would give A another 25 units under the first rule and nothing extra under the second.

**Why pay for capacity?** When an active share pays more than an idle one, an operator can profit by spending resources to win assignments. The [Rewards per Collateral proposal](system-design/Diva%20rewards%20allocation%20v3.md#rpc-rewards-per-collateral-mechanism) removes that incentive by dividing the operator reward pool in proportion to each operator's potential shares.

**What does that cost?** A new entrant can dilute existing operators' rewards before the network needs more capacity. In the [original stress test](system-design/Diva%20rewards%20allocation%20v3.md#criticisms), eligible capacity grows by half while the reward pool stays fixed. Each unit of capacity now earns two thirds of its former reward. The new operator faces the same lower rate.

The key assumption is how much operators spend just to stand ready. If active work costs substantially more, the [discussion of operating costs](system-design/Diva%20rewards%20allocation%20v3.md#better-prices-network-resources) leaves room to pay active and idle shares differently.

## Token collateral

The [collateral study](system-design/Diva%20collateral%20analysis%20v5.md) lists three questions. Two of them are empirical and need different evidence.

1. **What would the locked DIVA be worth in ether?** The model uses Rocket Pool data to estimate the mix of small and large operators. It then varies the amount of stake and the operator mix across scenarios. In the [version 5 workbook](diva_analysis_v5.xlsx), cells `Q3:Q10` on the **DIVA collateral analysis** sheet report the estimated value in ether. The first scenario multiplies total ether collateral by the fraction matched with DIVA and the collateral ratio (`K3 × O3 × P3`). Compare the results with the [scenario table](system-design/Diva%20collateral%20analysis%20v5.md#how-much-diva-collateral-can-we-expect-to-be-locked-in-the-system).
2. **Would locking up more tokens raise the project's valuation?** The study compares Lido, Rocket Pool and Stader over time, then looks more closely at the two protocols using token collateral. The [comparison](system-design/Diva%20collateral%20analysis%20v5.md#analyzing-collateral--fdv-across-projects) found too much variation and too few comparable cases to support a valuation premium. An estimate of token demand alone cannot answer the valuation question.

The remaining question is the [range of the DIVA to ether collateral ratio](system-design/Diva%20collateral%20analysis%20v5.md#what-is-the-possible-range-for-divaeth-collateral-ratio). The study reasons about it from operator and investor incentives. With an illustrative 10% risk premium, the model puts the floor at 0.9. Whether there is a ceiling depends on whether any operator holds more DIVA than they want to keep as an investment.

**A note on the data.** The paper discusses fully diluted valuation (FDV) relative to total value locked (TVL). The [Lido correlation script](https://github.com/markoinether/lst-correlations/blob/2d684a48db0765716acdf011c4407e438ed7bfa1/lido-tvl-mcap/lido_TVL_MCAP_correlation_clean.py#L9-L17) uses a column named `market_cap`. Market capitalization and FDV use different supply assumptions. Check the underlying series before interpreting that correlation as evidence about FDV.

## Restaking

The [restaking proposal](restaking/Diva%20restaking%20protocol%20system%20overview.md#operator-choice-mechanism) separates two decisions. Stakers and pooling modules choose which operators to back. Operators choose which services to apply to run, and each service sets its eligibility criteria.

Consider the paper's [oracle example](restaking/Diva%20restaking%20protocol%20system%20overview.md#benefits). An oracle service may want to exclude collateral already backing a particular data availability service. The proposal lets the operator run both services if it assigns separate collateral to each. The [job lifecycle](restaking/Diva%20restaking%20protocol%20system%20overview.md#avs-job-lifecycle) walks through how a service publishes its conditions, operators apply and payments begin.

## Revision timeline

| Date in 2024 | Change |
| --- | --- |
| January 26 | [First rewards and tokenomics analyses](https://github.com/markoinether/diva-system-design-analysis/commit/6c25472885f18a9f467316827e01ddb09cf37d9f) |
| February 8 | [Third version of the rewards analysis](https://github.com/markoinether/diva-system-design-analysis/commit/724cb8b0bfc2b37688bfd28fe65516e19c804b78) |
| February 9 | [Revision to the operator reward function](https://github.com/markoinether/diva-system-design-analysis/commit/a896e95907612a57061e03e5cb6e341fcbd222bb) |
| February 12 | [Analysis of harmful equilibria](https://github.com/markoinether/diva-system-design-analysis/commit/91859469943afb51912a37ed7c62ff68b22e294e). Under a variable reward rule, adding capacity can initially cut a large operator's earnings. The revision asks how long it takes to break even. |
| March 26 | [Restaking design and updated workbook](https://github.com/markoinether/diva-system-design-analysis/commit/5dd5beedd8a057a229312c8c18b158a83454ea26) |
| June 10 | [Pull request #1](https://github.com/markoinether/diva-system-design-analysis/pull/1) added the fifth collateral analysis and [merged into the original branch](https://github.com/markoinether/diva-system-design-analysis/commit/7a52611ae18f8307e6aed32c36fdb597ef68b908). |

## Working with the archive

For the reasoning behind the assignment rules, follow the [share distribution study](system-design/Diva%20share%20distribution%20analysis%20v3.md), the [key share pricing study](system-design/Diva%20keyshare%20price%20analysis%20v2.md) and the [comparison of different values of K](system-design/Diva%20setting%20variable%20K%20value%20analysis%20v2.md).

- The [operator distribution model](https://github.com/markoinether/operator-dist-modeling/tree/f5455f417b6d8de488cd9b68f42f06d3193b8e5d) contains the Python scripts and snapshots for Lido and Rocket Pool. The [validator cluster model](https://github.com/markoinether/cluster-modelling) includes the Python simulations, charts and research report. Both submodules are public.
- Some diagrams use Obsidian's Excalidraw plugin. The original notes also reference external charts and shared documents that may be unavailable.

*Editorial note, December 2026. The introduction, reading guide and two-operator example were prepared with assistance from OpenAI Codex. The original research files and their revision history are unchanged.*
