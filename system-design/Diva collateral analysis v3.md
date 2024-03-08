# Diva collateral analysis v3

- [Overview](#Overview)
- [Data sources](#Data%20sources)
- [Goal](#Goal)
- [What is the range for DIVA collateral ratio?](#What%20is%20the%20range%20for%20DIVA%20collateral%20ratio?)
	- [DIVA collateral ratio price floor](#DIVA%20collateral%20ratio%20price%20floor)
	- [DIVA collateral ratio price ceiling](#DIVA%20collateral%20ratio%20price%20ceiling)
		- [General welfare function for holding DIVA](#General%20welfare%20function%20for%20holding%20DIVA)
			- [Diva investor definition](#Diva%20investor%20definition)
			- [Examining player's investor preference $p_i$](#Examining%20player's%20investor%20preference%20$p_i$)
	- [Two resulting equilibria](#Two%20resulting%20equilibria)
		- [$\exists o_i$, Player (operator) with excess DIVA holdings exists](#$%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20exists)
		- [$!\exists o_i$, Player (operator) with excess DIVA holdings does NOT exist](#$!%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20does%20NOT%20exist)
- [What is the range for DIVA Mcap?](#What%20is%20the%20range%20for%20DIVA%20Mcap?)
	- [Analyzing other LST solutions](#Analyzing%20other%20LST%20solutions)
	- [How much collateral is locked by the competition, what impact does it have?](#How%20much%20collateral%20is%20locked%20by%20the%20competition,%20what%20impact%20does%20it%20have?)
	- [Notes & datapoints](#Notes%20&%20datapoints)
		- [Rocketpool](#Rocketpool)
		- [Lido](#Lido)
		- [Stader](#Stader)
			- [Stats](#Stats)
		- [Aave &Compound](#Aave%20&Compound)
	- [What effect does locking the token as a collateral have on the system?](#What%20effect%20does%20locking%20the%20token%20as%20a%20collateral%20have%20on%20the%20system?)
	- [How much collateral will be locked in the system?](#How%20much%20collateral%20will%20be%20locked%20in%20the%20system?)
- [Other notes](#Other%20notes)
	- [Things to avoid](#Things%20to%20avoid)
		- [Diva is NOT a collateral replacement](#Diva%20is%20NOT%20a%20collateral%20replacement)
		- [Short term vs long term plan](#Short%20term%20vs%20long%20term%20plan)
			- [Short term](#Short%20term)
			- [Long term](#Long%20term)


## Overview 
This analysis is trying to answer find good models & frameworks & analyze data in order to set & establish framework around setting appropriate collateral levels. 

## Data sources 

Getting operator topology that, num. + size of small stakers, num. + average size of big stakers. 
`Operator-dist-mdeling_repo/rocket_small_vs_big_operators.py`

Analysis regarding competition, calculations of DIVA collateral & most major caluclations
`diva_analysis.xlsx\DIVA collateral analysis`

Other data captured externally, defillama, dune, etc. 
`system-design\diva%collateral%notes`

## Goal
Get DIVA collateral as a function of total supply of divETH `Col_{diva}((divETH.totalSupply()))` 

Steps. 
1. We need to establish range for DIVA/ETH price, we need to find realistic ranges for DIVA collateral ratio. 
2. We need to know what is the range for DIVA Mcap, that gives us range for DIVA/ETH price. 
4. This gives us the final range interval for setting the DIVA collateral 



## What is the range for DIVA collateral ratio? 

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


## What is the range for DIVA Mcap? 

### Analyzing other LST solutions 

Here we look at other LST protocols. 
Our assumption is, that the success of the LST project is well captured by its TVL. This should be the case because it implies the revenue the protocol can generates & market share it has. 
If we assume TVL directly influences the project's market value, it's reasonable to assume that it will translate to it's valuation. We will use FDV (fully diluted valuation) instead of market cap.

We have analyzed these 3 projects. 
Lido, because it is the clear leader in the LST category, has been in staking since the beginning and dominates the current market. 
Rocketpool, it is a market leader in collateral based staking. 
Stader, younger clone of Rocketpool, also collateral based that has launched recently. 






### How much collateral is locked by the competition, what impact does it have? 


| 3/4/2024         | FDV / TVL ratio | Range(last year) | Trend  | Collateral based | Years live                   | ETH TVL   | market share | protocol token locked as coll. |
| ---------------- | --------------- | ---------------- | ------ | ---------------- | ---------------------------- | --------- | ------------ | ------------------------------ |
| Lido             | 0.1             | 0.13-0.09        | stable | FALSE            | ~3 (almost from start of BC) | 9,310,779 | 32.0%        | 0%                             |
| Rocketpool       | 0.15            | 0.9 - 0.15       | down   | TRUE             | ~2                           | 854,272   | 2.9%         | 57%                            |
| Stader           | 0.25            | 0.6-0.185        | down   | TRUE             | ~0.5(on Etherum)             | 133,655   | 0.5%         | 7%                             |
|                  |                 |                  |        |                  |                              |           |              |                                |
| TOTAL eth staked | 29,100,796      |                  |        |                  |                              |           |              |                                |

### Notes & datapoints
#### Rocketpool 

![](https://i.imgur.com/qsKz2Xa.png)

https://defillama.com/protocol/rocket-pool?mcap=true&tokenLiquidity=false&fdv=true&denomination=ETH&usdInflows=false&tokenPrice=false

![](https://i.imgur.com/mWSdkZq.png)
https://dune.com/web3academypro/rocketpool-tokenomics



![](https://i.imgur.com/fIAaKx8.png)

2024-03-04

RPL lock
$324M / 92680ETH -  at $31.87 RPL, $3,495.90ETH 


Rocketpool is suspect to this harmful feedback loop, where the lower the RPL price goes, the more it discourages old stakers to expend their operation due to their negative effective rewards. Since operators are forced to hold RPL in some direct ETH value, if the price of RPL goes down they loose both RPL rewards, as well as capital loss. 

Takeaway
We need to avoid in any communication creating direct link between DIVA & ETH collateral. DIVA collateral should be considered as a collateral boost,



#### Lido


![](https://i.imgur.com/3vU8bX2.png)
https://defillama.com/protocol/lido?mcap=true&fdv=true

Very stable ratio for the last year

#### Stader 

![](https://i.imgur.com/GhTAJ0V.png)
https://defillama.com/protocol/stader?mcap=true&fdv=true&denomination=ETH
##### Stats 
2024-03-06
circ. supply  37,652,645
price 1.10USD
ETH 3,817.78 
TVL 133798 ETH

fully-dil-Mcap/ETH-TVL ratio 165,509,314/(655*10^6) = 0.2526

Large difference between these two 

| Market Cap | $41,545,757 |
| ---- | ---- |
| Fully Diluted Valuation | $165,509,314 |

2,710,581 SD bonded -> 2,710,581/37,652,645 -> 0.0719
https://dune.com/stader_labs/node-operator-dashboard

ETH TVL 
https://dune.com/stader_labs/ethx-general-metrics


2024-03-07
TOTAL eth staked 29,100,796
stader eth staked 133,655


#### Aave &Compound


![](https://i.imgur.com/EfuwLq4.png)
https://defillama.com/protocol/aave?mcap=true&tvl=true&fdv=true

![](https://i.imgur.com/jGsIndw.png)
https://defillama.com/protocol/compound-finance?mcap=true&tvl=true&fdv=true


### What effect does locking the token as a collateral have on the system? 

There does not seem any strong directly observable effect based on the data. 


Conclusion

The best guestimation is that the Mcap more than anything reflects the expectation of the future value of the protocol. 

The protocol value is well captured by TVL and can be treated as some multiple of it, based on the token utility within the project. With mature projects we can see this multiple relatively stable. This hypothesis is supported by multiple data sources (Lido, Aave, Compound), with Lido being the most relevant here. 
Lido's ratio is has been by far the most stable from these three within the last year supporting the hypotheses. It is one of the most stable projects with regards to investors' expectations being the market leader with not much more room for growth and has not experienced any significant token unlocks within the last year. 

This however has no bearing on the value of the token at launch or shortly thereafter, since Mcap reflects mainly the market expectation of the future protocol success rather than a reality at hand. 


### How much collateral will be locked in the system? 

| Simplified table  | pre launch multiple | divETH TVL      | coll operated by small stakers  | ETH operated large stakers | ETH operated small stakers | num. large stakers | num. small stakers | ETH collateral large stakers | ETH collateral small stakers | ETH coll total | ETH col ratio  | ETH col ratio large NO | ETH col ratio small NO  | ratio of matched DIVA | Collateral ratio | Locked DIVA, (ETH value)  | TVLratio_{base} -> 0.1 | COLLratio 0.5 - ETH value | TVLratio_{base} - USD valueation | COLLratio 0.5 - USD valueation |
|-------------------|---------------------|-----------------|---------------------------------|----------------------------|----------------------------|--------------------|--------------------|------------------------------|------------------------------|----------------|----------------|------------------------|-------------------------|-----------------------|------------------|---------------------------|------------------------|---------------------------|----------------------------------|--------------------------------|
| Diva (Pre-launch) | 1                   |  125,629.00     | 25%                             | 94221.75                   | 31407.25                   | 972                | 15704              | 4967                         | 2243                         |  7,210.75      | 5.74%          | 4.0%                   | 1.8%                    | 0.8                   | 1.1              |  6,345.46                 |  12,562.90             |  18,844.35                |  43,918,642                      |  65,877,963                    |
| Diva PLx2         | 2                   |  251,258.00     | 15%                             | 213569.3                   | 37688.7                    | 2204               | 18844              | 11259                        | 2692                         |  13,951.44     | 5.55%          | 4.5%                   | 1.1%                    | 0.9                   | 1.1              |  13,811.92                |  25,125.80             |  37,688.70                |  87,837,284                      |  131,755,926                   |
| Diva PLx4         | 4                   |  502,516.00     | 10%                             | 452264.4                   | 50251.6                    | 4667               | 25126              | 23843                        | 3589                         |  27,432.81     | 5.46%          | 4.7%                   | 0.7%                    | 0.95                  | 1.1              |  28,667.28                |  50,251.60             |  75,377.40                |  175,674,568                     |  263,511,853                   |
| Diva PLx8         | 8                   |  1,005,032.00   | 6%                              | 944730.08                  | 60301.92                   | 9749               | 30151              | 49806                        | 4307                         |  54,113.51     | 5.38%          | 5.0%                   | 0.4%                    | 0.95                  | 1.1              |  56,548.62                |  100,503.20            |  150,754.80               |  351,349,137                     |  527,023,705                   |
| Diva PLx          | 16                  |  2,010,064.00   | 5%                              | 1909560.8                  | 100503.2                   | 19705              | 50252              | 100672                       | 7179                         |  107,850.97    | 5.37%          | 5.0%                   | 0.4%                    | 0.96                  | 1.1              |  113,890.62               |  201,006.40            |  301,509.60               |  702,698,274                     |  1,054,047,411                 |
| Diva PLx          | 32                  |  4,020,128.00   | 4.75%                           | 3829171.92                 | 190956.08                  | 39513              | 95478              | 201874                       | 13640                        |  215,513.91    | 5.36%          | 5.0%                   | 0.3%                    | 0.97                  | 1.1              |  229,953.34               |  402,012.80            |  603,019.20               |  1,405,396,548                   |  2,108,094,821                 |
| Diva PLx          | 64                  |  8,040,256.00   | 4.50%                           | 7678444.48                 | 361811.52                  | 79233              | 180906             | 404808                       | 25844                        |  430,651.76    | 5.36%          | 5.0%                   | 0.3%                    | 0.98                  | 1.1              |  464,242.60               |  804,025.60            |  1,206,038.40             |  2,810,793,095                   |  4,216,189,643                 |
| Diva PLx          | 128                 |  16,080,512.00  | 4.00%                           | 15437291.52                | 643220.48                  | 159296             | 321610             | 813855                       | 45944                        |  859,799.31    | 5.35%          | 5.1%                   | 0.3%                    | 0.99                  | 1.1              |  936,321.45               |  1,608,051.20          |  2,412,076.80             |  5,621,586,190                   |  8,432,379,285                 |
source: `diva_analysis\DIVA collateral analysis`



## Other notes

### Things to avoid 

#### Diva is NOT a collateral replacement 
- this narrative gives direct price to diva. This will probably be much worse than the potential it otherwise would.  

- Collateral should be thought of 



#### Short term vs long term plan 

##### Short term 

Get holders lock their tokens, for future rewards. These can be boosted with DIVA, do not position collateral at this stage as 

##### Long term 

What will be the long term equilibrium? 


-> work out mechanism for long term eq. + add short term diva rewards. 