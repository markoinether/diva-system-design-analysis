# Diva collateral analysis v5

- [Overview](#Overview)
- [Goal](#Goal)
- [Data sources](#Data%20sources)
- [How much DIVA collateral can we expect to be locked in the system?](#How%20much%20DIVA%20collateral%20can%20we%20expect%20to%20be%20locked%20in%20the%20system?)
- [What is the possible range for DIVA/ETH collateral ratio?](#What%20is%20the%20possible%20range%20for%20DIVA/ETH%20collateral%20ratio?)
	- [DIVA collateral ratio price floor](#DIVA%20collateral%20ratio%20price%20floor)
	- [DIVA collateral ratio price ceiling](#DIVA%20collateral%20ratio%20price%20ceiling)
		- [General welfare function for holding DIVA](#General%20welfare%20function%20for%20holding%20DIVA)
			- [Diva investor definition](#Diva%20investor%20definition)
			- [Examining player's investor preference $p_i$](#Examining%20player's%20investor%20preference%20$p_i$)
	- [Two resulting equilibria](#Two%20resulting%20equilibria)
		- [$\exists o_i$, Player (operator) with excess DIVA holdings exists](#$%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20exists)
		- [$!\exists o_i$, Player (operator) with excess DIVA holdings does NOT exist](#$!%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20does%20NOT%20exist)
- [What is the effect of DIVA-as-collateral use case on FDV?](#What%20is%20the%20effect%20of%20DIVA-as-collateral%20use%20case%20on%20FDV?)
	- [Protocols analyzed](#Protocols%20analyzed)
	- [Analyzing Collateral & FDV relationship across time](#Analyzing%20Collateral%20&%20FDV%20relationship%20across%20time)
		- [Does a protocol value (FDV) closely correlate with its TVL?](#Does%20a%20protocol%20value%20(FDV)%20closely%20correlate%20with%20its%20TVL?)
		- [Tested hypothesis](#Tested%20hypothesis)
		- [Results of correlation analysis](#Results%20of%20correlation%20analysis)
			- [Last year correlation](#Last%20year%20correlation)
			- [Correlation trends](#Correlation%20trends)
		- [Conclusion - Hypothesis not supported](#Conclusion%20-%20Hypothesis%20not%20supported)
			- [source](#source)
	- [Analyzing Collateral & FDV across projects](#Analyzing%20Collateral%20&%20FDV%20across%20projects)
		- [Conclusion - Hypothesis not supported](#Conclusion%20-%20Hypothesis%20not%20supported)
	- [Takeaway](#Takeaway)
	- [--------------------------------](#--------------------------------)
	- [Appendix 1 - additional data & graphs & comparisons](#Appendix%201%20-%20additional%20data%20&%20graphs%20&%20comparisons)
		- [Data sources](#Data%20sources)
		- [Lido](#Lido)
			- [FDV/TVL](#FDV/TVL)
			- [Result - Very stable FDV/TVL ratio](#Result%20-%20Very%20stable%20FDV/TVL%20ratio)
		- [Rocketpool](#Rocketpool)
			- [FDV/TVL](#FDV/TVL)
			- [Result](#Result)
				- [Possible reasons](#Possible%20reasons)
			- [Takeaway - using DIVA token as additional collateral is not recommended](#Takeaway%20-%20using%20DIVA%20token%20as%20additional%20collateral%20is%20not%20recommended)
		- [Stader](#Stader)
			- [Result](#Result)

## Overview 
This analysis is exploring the use of DIVA protocol token as a collateral within the system, by trying to answer these two main questions: 
1. How much DIVA collateral can we expect to be locked in the system? 
2. What is the possible range for DIVA/ETH collateral ratio?
3. What is the effect of DIVA-as-collateral use case on FDV?

It explores other models & frameworks & analyze data and tries to establish what relationship (if any) is between the protocol token used as collateral and its fully diluted valuation (FDV) and market cap (mCap). 


## Goal
Understand the effects of DIVA-as-collateral use case. 


## Data sources
Investigating correlation between mCap and TVL of similar projects.
`https://github.com/markoinether/lst-correlations/tree/main`

Getting operator topology that, num. + size of small stakers, num. + average size of big stakers. 
`Operator-dist-mdeling_repo/rocket_small_vs_big_operators.py`

Analysis regarding competition, calculations of DIVA collateral & most major calculations
`diva_analysis.xlsx\DIVA collateral analysis`


## How much DIVA collateral can we expect to be locked in the system? 


Here we have looked at how much collateral could be locked within the system at various network topologies. We have derived the network topology of from that of Rocketpool. From its operator data we have found the ratio of small / big operators, where small are defined as $\leq 15$. This is useful definition for us, as larger operators, pay fully discounted price per share, since this is the collateral of Kth share. 

The calculation of operator topology that, num. + size of small stakers, num. + average size of big stakers can be seen here:
`Operator-dist-mdeling_repo/rocket_small_vs_big_operators.py`

Here is a table approximating collateral in the system in various levels of TVL. 

| Simplified table  | pre launch multiple | divETH TVL    | coll operated by small stakers | ETH operated large stakers | ETH operated small stakers | num. large stakers | num. small stakers | ETH collateral large stakers | ETH collateral small stakers | ETH coll total | ETH col ratio | ETH col ratio large NO | ETH col ratio small NO | ratio of matched DIVA | Collateral ratio | Locked DIVA, (ETH value) | TVLratio_{base} -> 0.1 | COLLratio 0.5 - ETH value | TVLratio_{base} - USD valueation | COLLratio 0.5 - USD valueation |
| ----------------- | ------------------- | ------------- | ------------------------------ | -------------------------- | -------------------------- | ------------------ | ------------------ | ---------------------------- | ---------------------------- | -------------- | ------------- | ---------------------- | ---------------------- | --------------------- | ---------------- | ------------------------ | ---------------------- | ------------------------- | -------------------------------- | ------------------------------ |
| Diva (Pre-launch) | 1                   | 125,629.00    | 25%                            | 94221.75                   | 31407.25                   | 972                | 15704              | 4967                         | 2243                         | 7,210.75       | 5.74%         | 4.0%                   | 1.8%                   | 0.8                   | 1.1              | 6,345.46                 | 12,562.90              | 18,844.35                 | 43,918,642                       | 65,877,963                     |
| Diva PLx2         | 2                   | 251,258.00    | 15%                            | 213569.3                   | 37688.7                    | 2204               | 18844              | 11259                        | 2692                         | 13,951.44      | 5.55%         | 4.5%                   | 1.1%                   | 0.9                   | 1.1              | 13,811.92                | 25,125.80              | 37,688.70                 | 87,837,284                       | 131,755,926                    |
| Diva PLx4         | 4                   | 502,516.00    | 10%                            | 452264.4                   | 50251.6                    | 4667               | 25126              | 23843                        | 3589                         | 27,432.81      | 5.46%         | 4.7%                   | 0.7%                   | 0.95                  | 1.1              | 28,667.28                | 50,251.60              | 75,377.40                 | 175,674,568                      | 263,511,853                    |
| Diva PLx8         | 8                   | 1,005,032.00  | 6%                             | 944730.08                  | 60301.92                   | 9749               | 30151              | 49806                        | 4307                         | 54,113.51      | 5.38%         | 5.0%                   | 0.4%                   | 0.95                  | 1.1              | 56,548.62                | 100,503.20             | 150,754.80                | 351,349,137                      | 527,023,705                    |
| Diva PLx          | 16                  | 2,010,064.00  | 5%                             | 1909560.8                  | 100503.2                   | 19705              | 50252              | 100672                       | 7179                         | 107,850.97     | 5.37%         | 5.0%                   | 0.4%                   | 0.96                  | 1.1              | 113,890.62               | 201,006.40             | 301,509.60                | 702,698,274                      | 1,054,047,411                  |
| Diva PLx          | 32                  | 4,020,128.00  | 4.75%                          | 3829171.92                 | 190956.08                  | 39513              | 95478              | 201874                       | 13640                        | 215,513.91     | 5.36%         | 5.0%                   | 0.3%                   | 0.97                  | 1.1              | 229,953.34               | 402,012.80             | 603,019.20                | 1,405,396,548                    | 2,108,094,821                  |
| Diva PLx          | 64                  | 8,040,256.00  | 4.50%                          | 7678444.48                 | 361811.52                  | 79233              | 180906             | 404808                       | 25844                        | 430,651.76     | 5.36%         | 5.0%                   | 0.3%                   | 0.98                  | 1.1              | 464,242.60               | 804,025.60             | 1,206,038.40              | 2,810,793,095                    | 4,216,189,643                  |
| Diva PLx          | 128                 | 16,080,512.00 | 4.00%                          | 15437291.52                | 643220.48                  | 159296             | 321610             | 813855                       | 45944                        | 859,799.31     | 5.35%         | 5.1%                   | 0.3%                   | 0.99                  | 1.1              | 936,321.45               | 1,608,051.20           | 2,412,076.80              | 5,621,586,190                    | 8,432,379,285                  |
source: `diva_analysis\DIVA collateral analysis`





## What is the possible range for DIVA/ETH collateral ratio?

It is crucial to look at the collateral rate in terms of DIVA vs ETH collateral. This is because, operators could use, only ETH, or ETH+DIVA collateral. This create a relationship between them. In operator's eyes if DIVA collateral is too expensive (in ETH value compared to ETH collateral), there is no point for him to purchase it, since he can use ETH only. Moreover if DIVA becomes expensive he has an incentive to sell it for ETH and use only that as collateral. 

However there are two important caveats to this and DIVA would indeed be used as collateral in these two cases:
- operator is also a DIVA investor, already having a preference for holding it, thus no need for additional purchase.  
- operator can borrow DIVA from an investor. Investor would take highest rate provided for his DIVA he can get.

If we use DIVA as collateral within the system we cannot avoid this dynamic 

We will be examining DIVA collateral in terms of its ratio against ETH collateral. From the paragraph above, it should be clear that ratio of DIVA vs ETH collateral is what is important, since the collateral use case creates a link between them. 
### DIVA collateral ratio price floor 

$Col_{ratio} = Col_{diva}:Col_{eth}$ 

If DIVA can be used as collateral, it follows that if DIVA collateral is cheaper than ETH there is an incentive to use it in its stead.
Thus in a simplified model $Col_{diva}:Col_{eth}$ ratio should be $1:1$. 

The logic goes, that if the ratio moved below 1, let's so to 0.8 operators would take advantage of this and sold their ETH for DIVA and use that as a collateral instead and by this gain better capital efficiency. 

The obvious flaw with this logic is that in times of stress when DIVA/ETH price goes down, operators do not want to take on the volatility risk of holding DIVA and could prefer with lower capital efficiency. In the mature market it is reasonable to expect that operators would hedge their DIVA risk with purchasing derivatives (futures). However, especially in times of stress there could be a large premium operator would have to pay to purchase this protection. We can call this $DivaRiskPremium$ which let's say can be 10%. Also as DIVA becomes more used and liquid, we could expect this risk premium to trend down. 

This then would set the $Col_{ratio} = 1 - DivaRiskPremium = 0.9$

This could be effectively taken for DIVA price floor. 

$$Floor(Col_{ratio}) = 0.9$$
### DIVA collateral ratio price ceiling 

Isn't the price ceiling the same as price floor? Wouldn't operators whose DIVA collateral is worth more than ETH collateral just sell their DIVA for ETH? In the end they can reach higher capital efficiency by doing so. 

This is true, but only if we think of DIVA token as having purely collateral use-case and disregard its base use-case as a governance token. From other similar tokens and most notably Lido, we know that the governance alone gives it substantial value. There has recently been an important precedent of UNI token proposal that aims to capture some value from the system by introducing a protocol fee. It reasonable to expect that this is taken into account by investors & potential token holders of all DeFi protocols that have potential to capture fees.

So to summarize, operator who is not a DIVA investor, would indeed sell his DIVA collateral for ETH once  $Col_{ratio}\ > \ 1$. 

However there are two important cases when DIVA does not get sold above this ratio:
1.  **operator is** also a **DIVA investor**, already having a preference for holding it, thus no need for additional purchase.  
2.  **operator** can **borrow DIVA from an investor**. Investor would take highest rate provided for his DIVA he can get.

We see that what breaks the assumption of selling above 1 are investors within the system, so let's examine it further. 


#### General welfare function for holding DIVA

##### Diva investor definition
For the section below we define investor as any agent with preference for holding DIVA, who wants to hold it for any reason other than its use as collateral. 

Following the above definition, we can treat all potential players in the system as investors, who either want to hold positive amount of it, zero, or negative. In the market all of these preferences $p$ can be expressed in investors $i_i$ strategy $\sigma_i$ either by buying, selling or shorting. 

In a similar vein everyone can also be treated as an operator whose preference for holding DIVA as a collateral is expressed by his preference  $p'$. If a player within the system does not actually want to run any nodes his preference $p'$ equals zero.  

Thus the final player's strategy $\sigma_i$ for buying or selling DIVA can be calculated as the max value of his preferences. 
$$\sigma_i = max(p_i', p_i)$$


Note that this strategy encompasses everyone in the system. The player can be purely an operator, and holds DIVA only to use it as collateral his $p_i = 0$, whereas if somebody is purely a staker the same is true about his $p_i' = 0$. 

Now let's example investor preferences, their strategy dictated only their preference $p_i$: 

$$\sigma_i = p_i$$

##### Examining player's investor preference $p_i$
If investor's preference is positive his strategy is to buy DIVA. Assuming his $p_i$ is not directly dependent of amount of DIVA collateral within the system (let's assume this si the case now), *any risk adjusted yield* larger than zero is gut.  

From the investor's perspective; 
> If I can get safe yield for doing nothing, even, 0.5% yield is interesting. Also I am not an operator, and do not care if ETH collateral is more capital efficient. I believe DIVA will grow to overtake the ecosystem and go to the moon, thus I am somewhat oblivious to the DIVA collateral ratio. 

The investor's reasoning is a bit caricatured by design to get the point across. The point is that investors do not impose any hard ceiling for a DIVA price as operators would. Since most of DIVA tokens will be held by investors, operators do not determine the price, even if their preference is to sell. 

However, there is a soft ceiling, and this is because the assumption we made in the paragraph above is too strong: 
> *...Assuming his $p_i$ function is not directly dependent of amount of DIVA collateral within the system*

This is not realistic, because all public markets such as DIVA/ETH are second order chaotic systems, meaning the price is self referential and has feedback loops. 

There exist a soft cap on $Col_{ratio}$ because: 
> If an operator $o_i$  exists, who has no(or low) preference for holding DIVA and is using it as a collateral because it gives him better capital efficiency, he will unlock and sold at some point as $Col_{ratio}$ increases. 
> All other players (DIVA holders), know about the strategy of this player $o_i$, thus their strategy of optimizing returns tells them to sell before the operator $o_i$ sells. This is however dependent on the premise that other players in the system think that such a player $o_i$ exists. 


In other words it turns into a game of chicken, where some holders sell if they expect others to sell. 
However, from the logic also follows that this is only the case *If an operator $o_i$ exists*. It is also in realm of possibility to imagine, that in the long term equilibrium an operator like does not in fact exist. 

In this equilibrium, DIVA is only held by investors, who get other utility out of it, some of whom rent it to operators for some portion of the profit. Also, pure operators use only eth as collateral, or borrow DIVA for a market rate of rewards. 

### Two resulting equilibria 

The system can find two possible equilibria determined by an existence of a certain player and the assumption that other players know of it. 

Let's define the player type: 
player let's call him $o_i$ has a preferences $p_i'> p_i$ such that his DIVA balance is larger than his investor's preference, $balance_{i_{diva}} > p_i$

#### $\exists o_i$, Player (operator) with excess DIVA holdings exists

In this equilibrium, anytime $Col_{ratio}$ exceeds 1, all players expect $o_i$ to sell. 
However, in most cases the selling would not occur exactly $Col_{ratio} = 1$. The logic is that there is some cost connected with unstaking, both operational and in terms of gas. 
Also, other than at protocol launch, players within the system do not know, if $o_i$ exists or not. Hence if their investor preference $p$ dictates them to hold, the only reason for selling is because they believe they can buy cheaper later. Thus their strategy involves guesswork about other players within the system and doing Bayesian optimisation based on them assigned probability that such a player exists, multiplied by their expected profit. $P(\exists o_i)*Profit_{expected}$.

In this equilibrium we know that selling can occur at $Col_{ratio}>1$ . Counting in the costs of collateral switching and the uncertainty of actually being in this equilibrium, we could expect the ceiling to be at 1.5 or 2. We also need to count in the bull market FOMO, where players are overoptimistic, so let's say 2. 

$$Ceiling(Col_{ratio}) = 2$$


#### $!\exists o_i$, Player (operator) with excess DIVA holdings does NOT exist

In this equilibrium the price is not dictated by $Col_{ratio}$ at all but only by the investor preferences $p$. Since there is no connection between these two variables, there is no hard ceiling. 

$$Ceiling(Col_{ratio}) = \infty$$



## What is the effect of DIVA-as-collateral use case on FDV?

The game plan here was to look at a competition & find links between metrics & project's valuation.

### Protocols analyzed
We have analyzed these 3 Protocols. 
Lido, because it is the clear leader in the liquid staking token (LST) category, has been in staking since the beginning and dominates the current market. 
Rocketpool, it is a market leader in collateral based staking. 
Stader, younger clone of Rocketpool, also collateral based that has launched recently. 

### Analyzing Collateral & FDV relationship across time

#### Does a protocol value (FDV) closely correlate with its TVL? 

This is what we will be trying to answer. This could be the case because it implies the revenue the protocol can generates & market share it has. 

If we assume TVL directly influences the project's market value, it's reasonable to assume that it will translate to it's valuation. We will use FDV (fully diluted valuation) instead of market cap wherever possible (depending on the data sources). 

#### Tested hypothesis
The protocol value is well captured by TVL and can be treated as some multiple of it, based on the token utility within the project. With mature projects we can see this multiple relatively stable. 

Under the hypothesis that TVL well reflects protocol's success, we should find this to be strongly correlated with the FDV. However, if the project is in its infancy it is reasonable to assume that both the future TVL is uncertain and also the probability of getting to it. Since both strongly affect FDV the ratio should be more varied in the short term and less so in the long term.  

The logic behind this would be that investors are evaluating the project they are guesstimating the future steady state of the project and multiplying it by the probability of getting there. 

This implies that it should also be the case, that this link of FDV to TVL, captured by its ratio would become more strongly correlated as the time passes. 

#### Results of correlation analysis

##### Last year correlation
The correlation data from our analyzed staking protocols are inconclusive. Although we can see a very good correlation in Lido's case (0.67) and much worse correlation in Rocketpool's(0.26) the newest kid on the block Stader has comparable correlation(0.7) to that of Lido.  

##### Correlation trends 
Based on our hypthisis, we are looking for a trend, where correlation should correlate more strongly as the project matures. 

In Lido's case its lifetime correlation(0.75) it's actually larger than in last year(0.67). This does not support our hypthesis, but could be plausibly explained by the depegging event it experienced associated with the overall market crash. 

In Rocketpool's case the situation is even more tricky. It's token price has been falling off the cliff for the past year, actually making the correlation slightly negative(-0.34). The correlation being so small it being negative does not hold much weight, also its overall correlation although positive (0.26) is even smaller and also inconclusive.

In Staders case we can clearly see this trend. Last year correlation is 0.7, whereas overall correlation for its lifetime(0.44). 

#### Conclusion - Hypothesis not supported
Our hypothesis is supported only by Stader's data. Although we are ready to accept different levels of sensitivity between FDV/TVL, we are looking for the trend to be present across all projects. We have found it only in Stader's case thus this hypothesis is rejected and we cannot conclusively say there is some direct link between FDV and TVL.

##### source
The calculations & correlation levels used below are calculated in this repository below:
[lst-correlations/lido-tvl-mcap/lido\_TVL\_MCAP\_correlation\_clean.py at main · markoinether/lst-correlations · GitHub](https://github.com/markoinether/lst-correlations/blob/main/lido-tvl-mcap/lido_TVL_MCAP_correlation_clean.py)


### Analyzing Collateral & FDV across projects

The projects compared were Rocketpool & Stader, which have somewhat similar tokenomics & token locking mechanism.

| 3/4/2024         | FDV / TVL ratio | Range(last year) | Trend  | Collateral based | Years live                   | ETH TVL   | market share | protocol token locked as coll. |
| ---------------- | --------------- | ---------------- | ------ | ---------------- | ---------------------------- | --------- | ------------ | ------------------------------ |
| Lido             | 0.1             | 0.13-0.09        | stable | FALSE            | ~3 (almost from start of BC) | 9,310,779 | 32.0%        | 0%                             |
| Rocketpool       | 0.15            | 0.9 - 0.15       | down   | TRUE             | ~2                           | 854,272   | 2.9%         | 57%                            |
| Stader           | 0.25            | 0.6-0.185        | down   | TRUE             | ~0.5(on Etherum)             | 133,655   | 0.5%         | 7%                             |
|                  |                 |                  |        |                  |                              |           |              |                                |
| TOTAL eth staked | 29,100,796      |                  |        |                  |                              |           |              |                                |
|                  |                 |                  |        |                  |                              |           |              |                                |


#### Conclusion - Hypothesis not supported
We can see in the data above that FDV / TVL ratio of both projects had a huge variance in the last year. Also we do not see any strong correlation between the ratio of tokens locked in the system and the effect on the ratio. In Rocketpool's case 57% of all tokens are locked in the system and in Stader's only modest 7%. 
Due to the large variance in the ratio is hard to say anything about relationship between collateral & ratio from the data. It can also be argued that we are not comparing apples to apples here as both projects are at different maturity stages. 

To sum up, we have not found any data supporting the tested hypothesis from this comparison.   




### Takeaway

We have not found any data to support our tested hypothesis and we have no data to suggest that the amount of protocol token locked as a collateral in the system has positive effect on the project valuation.  

It could still be the case that having protocol token being used in the system as collateral has some effect on the project valuation, with the effect being more qualitative than quantitative, simply that this added utility for the token sets higher floor price for the project than it would have had without it without any direct link between the amount locked and the FDV / TVL ratio. 


-------------------------------- 





















### -------------------------------- 






### Appendix 1 - additional data & graphs & comparisons

#### Data sources
Analysis regarding competition, calculations of DIVA collateral & most major calculations can be found in
`diva_analysis.xlsx\DIVA collateral analysis`

Other data captured externally, defillama, dune, etc. 
`system-design\diva%collateral%notes`


This table well captures the important metrics & relationships between them

| 3/4/2024         | FDV / TVL ratio | Range(last year) | Trend  | Collateral based | Years live                   | ETH TVL   | market share | protocol token locked as coll. |
| ---------------- | --------------- | ---------------- | ------ | ---------------- | ---------------------------- | --------- | ------------ | ------------------------------ |
| Lido             | 0.1             | 0.13-0.09        | stable | FALSE            | ~3 (almost from start of BC) | 9,310,779 | 32.0%        | 0%                             |
| Rocketpool       | 0.15            | 0.9 - 0.15       | down   | TRUE             | ~2                           | 854,272   | 2.9%         | 57%                            |
| Stader           | 0.25            | 0.6-0.185        | down   | TRUE             | ~0.5(on Etherum)             | 133,655   | 0.5%         | 7%                             |
|                  |                 |                  |        |                  |                              |           |              |                                |
| TOTAL eth staked | 29,100,796      |                  |        |                  |                              |           |              |                                |


Alll these datapoints were sampled to the end of February 2024. 

#### Lido

##### FDV/TVL
![](https://i.imgur.com/3vU8bX2.png)
https://defillama.com/protocol/lido?mcap=true&fdv=true

##### Result - Very stable FDV/TVL ratio
What we were looking for with Lido is a stable link between FDV and TVL, thus somewhat stable FDV/TVL. 


#### Rocketpool 

##### FDV/TVL
![](https://i.imgur.com/qsKz2Xa.png)

https://defillama.com/protocol/rocket-pool?mcap=true&tokenLiquidity=false&fdv=true&denomination=ETH&usdInflows=false&tokenPrice=false

![](https://i.imgur.com/mWSdkZq.png)
https://dune.com/web3academypro/rocketpool-tokenomics



![](https://i.imgur.com/fIAaKx8.png)


##### Result
The FDV seems to be divorced from TVL. This is in direct opposition the the assumption that FVD is linked to TVL

###### Possible reasons

**Harmful feedback loop**

Rocketpool's mechanism of using RPL as a part of collateral brings large amount of variance & uncertainty to the operators' bottom line. This is because when they run at their most capital efficient (8ETH pools) they are required to hold a large part of their collateral in RPL (worth 2.4ETH) **30%!** 

While everyone is happy while RPL goes up, things go sour quickly when it goes down. The problem is further exasperated by keeping the required RPL balance relative, meaning if RPL price goes down, operators become undercollateralized. 
 
Rocketpool is suspect to this harmful feedback loop, where the lower the RPL price goes, the more it discourages old stakers to expend their operation due to their negative effective rewards. Since operators are forced to hold RPL in some direct ETH value, if the price of RPL goes down they loose both RPL rewards, as well as their ETH denominated capital.

##### Takeaway - using DIVA token as additional collateral is not recommended
Using using DIVA token as additional collateral is not recommended. This is because we need to avoid in any communication creating direct link between DIVA & ETH collateral. DIVA collateral should be considered as a collateral boost,




#### Stader 

![](https://i.imgur.com/GhTAJ0V.png)
https://defillama.com/protocol/stader?mcap=true&fdv=true&denomination=ETH

##### Result
FDV and TVL seem to be correlated, the magnitude of this is not clear from this graph, for more detailed correlation analysis see section [[#Correlation trend]]
