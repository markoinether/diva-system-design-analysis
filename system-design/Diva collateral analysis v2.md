# Diva collateral analysis v2

- [Goal](#Goal)
	- [Things to avoid](#Things%20to%20avoid)
		- [Diva is NOT a collateral replacement](#Diva%20is%20NOT%20a%20collateral%20replacement)
		- [Short term vs long term plan](#Short%20term%20vs%20long%20term%20plan)
			- [Short term](#Short%20term)
			- [Long term](#Long%20term)
- [What is the range for DIVA Mcap?](#What%20is%20the%20range%20for%20DIVA%20Mcap?)
	- [Analyzing other LST solutions](#Analyzing%20other%20LST%20solutions)
	- [How much collateral is locked by the competition, what impact does it have?](#How%20much%20collateral%20is%20locked%20by%20the%20competition,%20what%20impact%20does%20it%20have?)
		- [mCAP / TVL ratio](#mCAP%20/%20TVL%20ratio)
		- [Rocketpool data 2024-03-04](#Rocketpool%20data%202024-03-04)
			- [What effect does locking the token as a collateral have on the system?](#What%20effect%20does%20locking%20the%20token%20as%20a%20collateral%20have%20on%20the%20system?)
	- [Simple valuation model based on RPL data](#Simple%20valuation%20model%20based%20on%20RPL%20data)
		- [Assumptions](#Assumptions)
			- [Base mCAP / TVL ratio](#Base%20mCAP%20/%20TVL%20ratio)
			- [collateral utility premium](#collateral%20utility%20premium)
	- [Valuation based on TVL + collateral](#Valuation%20based%20on%20TVL%20+%20collateral)
	- [Takeaways](#Takeaways)
	- [How much collateral will be locked in the system?](#How%20much%20collateral%20will%20be%20locked%20in%20the%20system?)
- [What is the range for DIVA collateral ratio?](#What%20is%20the%20range%20for%20DIVA%20collateral%20ratio?)
	- [DIVA collateral ratio price floor](#DIVA%20collateral%20ratio%20price%20floor)
	- [DIVA collateral ratio price ceiling](#DIVA%20collateral%20ratio%20price%20ceiling)
		- [General welfare function for holding DIVA](#General%20welfare%20function%20for%20holding%20DIVA)
			- [Diva investor definition](#Diva%20investor%20definition)
			- [Examining player's investor preference $p_i$](#Examining%20player's%20investor%20preference%20$p_i$)
	- [Two resulting equilibria](#Two%20resulting%20equilibria)
		- [$\exists o_i$, Player (operator) with excess DIVA holdings exists](#$%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20exists)
		- [$!\exists o_i$, Player (operator) with excess DIVA holdings does NOT exist](#$!%5Cexists%20o_i$,%20Player%20(operator)%20with%20excess%20DIVA%20holdings%20does%20NOT%20exist)
		- [What are the limits of DIVA required collateral?](#What%20are%20the%20limits%20of%20DIVA%20required%20collateral?)
	- [Next steps](#Next%20steps)


## Goal
Get DIVA collateral as a function of total supply of divETH `Col_{diva}((divETH.totalSupply()))` 

Steps. 
1. We need to know what is the range for DIVA marketCap, that gives us range for DIVA/ETH price. 
2. Once we have range for DIVA/ETH price, we need to find realistic ranges for DIVA collateral ratio. 
3. This gives us the final range interval for setting the DIVA collateral 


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

## What is the range for DIVA Mcap? 

### Analyzing other LST solutions 

Here we look at other LST protocols. 
Our assumption is, that the success of the LST project is well captured by its TVL. This should be the case because it implies the revenue the protocol can generates & market share it has. 
If we assume TVL directly influences the project's market value, it's reasonable to assume that it will translate to it's valuation. We will use FDV (fully diluted valuation) instead of market cap.

We have analyzed these 3 projects. 
Lido, because it is the clear leader in the LST category, has been in staking since the beginning and dominates the current market. 
Rocketpool, it is a market leader in collateral based staking. 
Stader, younger clone of Rocketpool, also collateral based that has launched recently. 


| 3/4/2024         | FDV / TVL ratio | Range(last year) | Trend  | Collateral based | Years live                   | ETH TVL   | market share | protocol token locked as coll. |
| ---------------- | --------------- | ---------------- | ------ | ---------------- | ---------------------------- | --------- | ------------ | ------------------------------ |
| Lido             | 0.1             | 0.13-0.09        | stable | FALSE            | ~3 (almost from start of BC) | 9,310,779 | 32.0%        | 0%                             |
| Rocketpool       | 0.15            | 0.9 - 0.15       | down   | TRUE             | ~2                           | 854,272   | 2.9%         | 57%                            |
| Stader           | 0.25            | 0.6-0.185        | down   | TRUE             | ~0.5(on Etherum)             | 133,655   | 0.5%         | 7%                             |
|                  |                 |                  |        |                  |                              |           |              |                                |
| TOTAL eth staked | 29,100,796      |                  |        |                  |                              |           |              |                                |





### How much collateral is locked by the competition, what impact does it have? 


| 3/4/2024   | FDV / TVL ratio | Range(last year) | Trend  |
| ---------- | --------------- | ---------------- | ------ |
| Lido       | 0.1             | 0.13-0.09        | stable |
| Rocketpool | 0.15            | 0.9 - 0.15       | down   |
| Stader     | 0.25            | 0.6-0.185        | down   |


Other Defi 
aave 0.17
compound 0.22


#### Rocketpool data 2024-03-04
This is the main comparable competition 

RPL locked
$324M / 92680ETH -  at $31.87 RPL, $3,495.90ETH 

RPL mCap 
180000ETH


##### What effect does locking the token as a collateral have on the system? 

There does not seem any strong directly observable effect based on the data. 


Conclusion

The best guestimation is that the Mcap more than anything reflects the expectation of the future value of the protocol. 

The protocol value is well captured by TVL and can be treated as some multiple of it, based on the token utility within the project. With mature projects we can see this multiple relatively stable. This hypothesis is supported by multiple data sources (Lido, Aave, Compound), with Lido being the most relevant here. 
Lido's ratio is has been by far the most stable from these three within the last year supporting the hypotheses. It is one of the most stable projects with regards to investors' expectations being the market leader with not much more room for growth and has not experienced any significant token unlocks within the last year. 

This however has no bearing on the value of the token at launch or shortly thereafter, since Mcap reflects mainly the market expectation of the future protocol success rather than a reality at hand. 

The difference between lido, whose token has no use in the system is ~50% in the mCap/TVL ratio. (0.15/0.1)


Tokens locked / Mcap
317/625M = 0.5

does 50% token lock give +50% additional  mCAP???? 

-> let's assume true, what does it mean about diva? 



### Simple valuation model based on RPL data 

#### Assumptions

##### Base mCAP / TVL ratio
This valuation model is based on mCAP / TVL ratio in short, $TVLratio$. 
We will take Lido to determine the base TVL ratio. 
It is a clear market leader with a long history, with most of its tokens already unlocked. Also its $TVLratio$ has been quite stable  for the past year at ~**0.1** (10%). We will consider this to be the base TVL ratio or $TVLratio_{base}$.
This should provide us with base value of LST project, whose token is not used as a collateral. 


##### collateral utility premium
If we assume the mCAP / TVL ratio as a good valuation model, from the data we could argue there should be a premium.  It seems logical that there would be a premium and it would be directly connected to the utility of the protocol token in the system as a collateral. Argument for this is two fold. Firstly, token has larger utility, secondly there is less liquid supply on the market, since some of it is locked as collateral.  

If we look at the data, the premium and locked capital both are roughly 50% in Rocketpool's case. 
50% of all RPL is locked as collateral and also its $TVLratio$ is 50% higher(0.15) than that of the base ratio derived form Lido(0.1). It can be said that 50% of the RPL is utilized and has use in the system and this determines the extra bonus in the RPL valuation. 

$TVLratioMultiplier$, we get by dividing the base rate by the project rate. In our case Lido has 1 while rocketpool has currently 1.5. 

If we discount the collateral within the system and look at liquid mCap, (totalRPL-collateralRPL) we get liquid_mCAP/TVL ratio of 7.7% which is a bit lower than Lido's 10%.

Even though the relationship between liquid tokens do not explain 100% of the difference between the ratios they do map quite well and are a good proxy. 
It also could be argued that the difference between these values is explained by RPL having a tangible use case within the system, hence the 2.3% premium. 

### Valuation based on TVL + collateral

Let's imagine that in Diva the collateral use will translate into the token value in the same manner as in Rocket pool. The market cap would be determined 2 things. The TVL of the project and the percentage of its market cap that is rendered illiquid, by use as collateral within the system described as $COLLratio$.  

$$TVLratio_{diva} = TVLratio_{base} + TVLratio_{base}*\frac{\sum{Collateral_{diva}}}{mCap_{diva}}$$

In the case of Rocketpool the values are as follows. 

$$TVLratio_{diva} = 0.1 + 0.1*\frac{ 10,240,000}{20,141,646}= 0.1 + 0.1*0.5 = 0.15$$

Also this gives us directly the market cap of DIVA from knowing ETH TVL in the system as well as Collateral / mCap ratio. 

$$mCap = TVLratio_{diva} * TVL_{eth} $$

This gives us the final valuation: 

$$mCap =  TVL_{eth} \Big (TVLratio_{base} + TVLratio_{base}*\frac{\sum{Collateral_{diva}}}{mCap_{diva}} \Big )$$


### Takeaways 

Even if this valuation is far from perfect, it gives us some ballpark number for a final mCap of the DIVA token. At launch there will be a growth premium, expressed as a bet by the investors on what would be the Diva's TVL in 5 years (steady state) times the probability of getting there. 


### How much collateral will be locked in the system? 

let's say 80% of TVL ETH will have allocated corresponding DIVA 




| Simplified table | pre launch multiple | divETH TVL | coll operated by small stakers | ETH col ratio small NO | ratio of matched DIVA | Locked DIVA ETH value |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Diva (Pre-launch) | 1 | 125,629 | 25% | 1.8% | 0.8 | 5769 |
| Diva PLx2 | 2 | 251258 | 15% | 1.1% | 0.9 | 12556 |
| Diva PLx4 | 4 | 502516 | 10% | 0.7% | 0.95 | 26061 |
| Diva PLx8 | 8 | 1005032 | 6% | 0.4% | 0.95 | 51408 |
| DIVA = rocktepool TVL |  | 838,168 | 6% | 0.4% | 0.95 | 42873 |

Here is a good table showing possible lockup of DIVA, expressed as ETH value. 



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





#### What are the limits of DIVA required collateral? 


- how high / low can we go? 
	- described as % of ETH collateral
		- can we go Col_{diva} = 5x Col_{eth} ?  
### Next steps 

- ? determine DIVA price based on latest valuation 
- try to require DIVA as multiples of ETH collateral 
	- analyze what effects does large DIVA col have 
	- 