# Diva tokenomics mechanisms analysis

- [[#Overview|Overview]]
- [[#Question to analyze|Question to analyze]]
- [[#Mechanisms|Mechanisms]]
	- [[#Mechanisms#DIVA as an operator collateral|DIVA as an operator collateral]]
			- [[#Expected goals / motivations for this mechanism|Expected goals / motivations for this mechanism]]
			- [[#Observations|Observations]]
	- [[#Mechanisms#DIVA as network fee|DIVA as network fee]]

## Overview 
The goal of this analysis is to identify & analyze different mechanisms that might be useful & practical to implement. Two main mechanisms were identified & analyzed. One is a network fee that represents a direct value capture by the protocol and the use as a collateral. The latter is an indirect value capture mechanisim that increases DIVA value by locking some portion of liquid supply as a collateral and giving additional use case to the token. Both mechanisms are strictly non-interactive with each other, can be combined or used separately, thus were analyzed independently.   


## Question to analyze 

- What are the effects of proposed mechanisms? 
- What is the targeted DIVA valuation? 
	- limits imposed on value extraction
		- hard limits 
			- be competitive & better than competition 
		- soft limits
			- higher value capture for protocol => less value for system users (Stakers, Operators)
	- base case fee burn see `diva tokenomics fee value capture`
- 2 main mechanisms
	- network fee
		- ? is fee burn problematic?
			- -> analyze mechanisms already employing it
				- MKR 
	- operator collateral
- Do we want / need to use both mechanisms? 
	- why, why not? 


## Mechanisms 
### DIVA as an operator collateral 

##### Expected goals / motivations for this mechanism

> ? are these all the effects for employing this mechanism? 

- additional DIVA value driver 
	- removes some DIVA from circulating supply 
- aligning operator incentives 
	- if *Operators* = DIVA holders(*Investors*), aligns their incentives with the network.


##### Observations
- there are 3 mayor agent roles each one's utility function $u_i()$ of agent $a_i$  is dominated by single variable. In reality these roles overlap but is is useful to think of each of them separately as in aggregate they will try to skew the system to maximize their utility function. 
- *Stakers* - their utility is dominated by maximising yield on their capital in ETH, thus for simplification lets assume that best utility for stakers is achieved as $u_s()$ = $max(yield_{eth})$ 
- *Operators* - their utility is dominated for maximising yield for their work & hardware, their utility is also worsened by capital requirement $u_o()$ = $max(yield_{work})$ 
- *Investors* - their utility is dominated by maximising yield on their capital in DIVA, thus for simplification lets assume that best utility for investors is achieved as $u_d()$ = $max(yield_{diva})$ 
- Interesting observation is that these distinct roles are in direct conflict when maximizing their utility. It is because in our and most mechanisms *Operator* yield is taken from the *Staker's* yield and also any value capture mechanism in DIVA is directly or indirectly capturing value from the system, which means either from *Stakers* or *Operators* or both. %% Is this true in the DIVA collateral case? only if $\Delta$ for $u_o$ between DIVA vs ETH col. is negative, which should be the case for all safe cases where DIVA col > ETH col %%
- It is reasonable to expect that the true utility $u$ of any agent $i$ can be better characterized as the sum of the three utility functions $u_i(a_i)$ = $u_s(a_i) + u_w(a_i) + u_d(a_i)$. Still if we try to reason about their strategy $v_i$ and increase in one partial utility function results in decreasing others, it will still be the case that the pivotal agents(agents who drive strategy decisions) are those whose utility function $u_i$ is dominated by one variable. 
	- This follows from the fact, that a strategy decision $d$ for agents with heterogeneous utility function e.g. $u_i(d)$ = $0.5*u_s(d) + 0.5*u_w(d) + 0*u_d(d)$ much less affects their $u_i$ since while decreasing $u_w(d)$, it increases their utility $u_s(d)$  thus for them the final utility will not change nearly as much as for agents whose utility function is one sided and looks closer to this $u_i(d)$ = $1*u_s(d) + 0*u_w(d) + 0*u_d(d)$ => pure *Staker*
	- Thus the final strategy undertaken by the system $V$ is forced by agents with a utility function dominated by one partial one. 
		- The moral of the story is that the system should focus on pivotal agents and try to determine the effect of the mechanism on their utilities and avoid mechanisms that force-combine these roles together whenever possible.  


- positive effects  
	- additional DIVA value driver 
		- removes some DIVA from circulating supply 
			- establishes a price floor for the DIVA token 
	- aligning operator incentives 
		- if *Operators* = DIVA holders(*Investors*), aligns their incentives with the network.

- bond effects 
	- forcing function *Operators* => *Investors* 
		- If it is more profitable grouping these there is a forcing function for *Operators* to become *Investors* 
	- ties DIVA value to ETH value or only creates a price floor? -> price floor only 
		- price floor -> DIVA col ~ ETH col
			- any time Operator can reach better capital efficiency with using DIVA as collateral they will do so, since they can just borrow diva against eth 
				- Effectiveness is lowered 
					- lending collateral inefficiency  (LTV - Loan to value ~60-70%)
					- added risk of liquidation
			- effect
				- security property of the bond is strictly worse
				  it's reasonable to expect that any network attack would drive down DIVA price, actually making any attack worse as if ETH collateral was provided. (assuming the size of DIVA col. ~ ETH col.) 
					- ? what if bond(DIVA) >> bond(ETH)
						- Security assumption could hold
						- ?negative effect 
							- system favors incumbents 
								- DIVA holders & early investors are in much better position
						- ? is there incentive to sell diva? 
							- If *Operator* !=  *Token speculator* 
								- sells DIVA for eth / repays ETH loan 
							- If *Operator* =>  *Token speculator* 
								- ? no effect 
					- base ETH col with vs without additional DIVA 
						- without
							- Less capital needed 
						- with
							- More capital needed to account for DIVA price movements 
							- Necessity to guess max DIVA price drop 
							- Questionable security benefit
								- attacker borrows DIVA to for col., this is effectively short position, so if the attack is successful, the amount he needs to pay back his debt is significantly less 
								- what would be the assumption, by how much can DIVA/ETH price plummet under network attack? 
									- are we confident in this assumption? 


- neutral effects 
	- makes Operators Investors strictly better off than Operators non-investors 
		- reasoning 
			- Operators Investors already have a preference for holding DIVA, thus DIVA collateral is not really an added capital expense, as they would be holding it anyway, basically not counting DIVA towards operating capital when calculating RCM(reward capital multiplier). 
		- positive effects
			- better operator alignment? 
				- ?what exactly can protocol gained by this?
					- uncertain if network attacks are less / more profitable 
						- the larger DIVA col. is expected the less profitable network attack is 
	- ? Operator skewed governance
		- is it a good thing if governance is Operator dominated? 
			- not neceserally, I would argue that Stakers are the main driver of the project success, if governance skews more heavily toward operator preferences the project may become less competitive over time. 
				- ? aren't we seeing this playing out in RocketPool? 
					- IMO one of the reasons why rocketpool struggles with low market share is because it's LST yield is less competitive( -13% 2023-12-21(3.3 vs 3.8(Lido))). Also the conversation seems mostly to be about how to make operator profits better, there is no convo about penalizing non-performing operators / lowering operator profits.



 - negative effects 
	- makes collateral requirement harder to reason about 
		- how much more DIVA denominated collateral is needed to provide the same level of security as in ETH? 
	- creating additional complexity in the system
		- *Investors* <> *Operators* market 
			- this mechanism creates another market where *Investors* supply DIVA for basically any yield larger than risk they are undertaking and *Operators* are willing to pay any price that still results in better overall yield for them (higher RCM) 
				- We can see an example of this in Rocketpool already 
					- [Draft Proposal: Expanding Rocketpool's Market Reach with No-RPL-Bonded Megapools - Node Operator Experience - Rocket Pool Forum](https://dao.rocketpool.net/t/draft-proposal-expanding-rocketpools-market-reach-with-no-rpl-bonded-megapools/2021?u=valdorff) 
	- - ?Lowering the potential operator set?
		- If *Operators-Investors* have larger utility from participating than *Operators-Non-Investors* assuming operator rewards are dynamic (rewards distributed pro rata to whole operator set) the latter cohort will participate in the system only after all *Operators-Investors* have provided their resource and their CoS has been depleted. Also note that *Operators-Investors* require lower $yield_{eth}$ since they can discount their CM(collateral multiplier) by the DIVA provided. Thus *Operators-Non-Investors* would join the system only if their lower yield is still better than that they can receive elsewhere or have more spare collateral than they can utilize elsewhere or if efficient market of uncollaterlalized DIVA borrowing exists.  
	- Operator set ossification 
		- operators who joined the network at the beginning got hold of DIVA collateral early pay much less for their DIVA col (in eth terms)
			- If DIVA col is constant, after some time, providing DIVA col is prohibitive for new operators. Early operators have better profits than later ones 



### DIVA as network fee
Some portion of the staking rewards (1-2%) are used to automatically buy DIVA which is then burned. (roughly same effect as directly redistributing the rewards but without the legal implications). This creates a demand pressure on DIVA directly proportional to the ETH TVL thus creating a direct link between TVL and DIVA token price.     


- observations 
	- straight forward value transfer mechanism 
	- clean, elegant, easy to reason about 
	- l
- effects
	- lowers yields for *Stakers* & *Operators*
	- direct value capture for DIVA
		- more TVL => more value to DIVA => higher mCap
		- see ballpark numbers in [[sheet]] 
	- DIVA investors have direct incentive to drive TVL to the system
		- This seems like the main incentive we are going for. 
- setting the variable 
	- 1-2% seems reasonable 
		- seems good compromise
	- possible range 
		- ceiling 
			- the high limit is set by the overall staking ecosystem for both *Stakers'* and *Operators* and the efficiency of DIVA system with regards to *Operators*. It directly cuts to the profits of both groups, both need to have overall profitability that warrants their participation in the system.
		- floor 
			- the low amount is set by the operational costs that the system must cover. Development, gas etc.
			- 