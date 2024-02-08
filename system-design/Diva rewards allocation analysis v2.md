# Diva rewards allocation analysis v2



- [[#Overview|Overview]]
- [[#Definitions|Definitions]]
	- [[#Definitions#Assumptions|Assumptions]]
	- [[#Definitions#Attacks|Attacks]]
	- [[#Definitions#RpS (Rewards per Share) Static pro rata rewards|RpS (Rewards per Share) Static pro rata rewards]]
	- [[#Definitions#RpS (Rewards per Share) Dynamic pro rata rewards|RpS (Rewards per Share) Dynamic pro rata rewards]]
		- [[#RpS (Rewards per Share) Dynamic pro rata rewards#mechanism overivew|mechanism overivew]]
	- [[#Definitions#RpC (Rewards per Collateral) Dynamic pro rata rewards|RpC (Rewards per Collateral) Dynamic pro rata rewards]]
	- [[#Definitions#Hybrid solution|Hybrid solution]]
	- [[#Definitions#Rewards allocation Dynamic vs Static|Rewards allocation Dynamic vs Static]]
		- [[#Rewards allocation Dynamic vs Static#stakers / operators rewards (operator / operators -> static)|stakers / operators rewards (operator / operators -> static)]]
			- [[#stakers / operators rewards (operator / operators -> static)#static (default)|static (default)]]
			- [[#stakers / operators rewards (operator / operators -> static)#dynamic|dynamic]]
		- [[#Rewards allocation Dynamic vs Static#operator / operators rewards (stakers / operators rewards -> static)|operator / operators rewards (stakers / operators rewards -> static)]]
			- [[#operator / operators rewards (stakers / operators rewards -> static)#static (default)|static (default)]]
			- [[#operator / operators rewards (stakers / operators rewards -> static)#dynamic|dynamic]]
		- [[#Rewards allocation Dynamic vs Static#operator / operators rewards -> dynamic (stakers / operators rewards -> dynamic)|operator / operators rewards -> dynamic (stakers / operators rewards -> dynamic)]]
	- [[#Definitions#Node performance|Node performance]]
	- [[#Definitions#General observations|General observations]]
		- [[#General observations#Genesis|Genesis]]


## Overview 
Here are analyzed the different ways of distributing rewards within the system. Firstly between Operators and Stakers, Secondly amongst Operators themselves. The analysis tries to analyze what effects each of different distribution paradigms could have on the overall system it's dynamics & stability. 

## Definitions

$s_a$ - active shares - shares already active within the network 
$s_p$ - potential shares - all shares that the network can potentially support (including active ones) based on locked collateral  
$s_u$ - unassigned shares - $(s_p-s_a)$ shares that could be potentially allocated based on available collateral   

 $ratio = s_a/s_p$ -  active shares vs potential shares can be more easily targeted 
	-  $\lim_{ratio\to 0}$ ,  $\lim_{ratio\to 1}$ 
		- Both limits are bad for different reasons

### Type of Rewards

- Stakers / Operators


- 1 Operator / All operators 
### Assumptions

- NO costs
	- 10% operational 
		- 90% node setup(**Important!**), 10% node operation
			- ? what is the gas cost of registering 1st, 2nd, Nth NO share?  `?shamirQ`
				-  -> this should be close to zero. 
	- 90% capital
		- uniform cost of capital is assumed, the reverse would mean first ETH is more costly for the NO than 100th



### Attacks 

- NO floods network with many operators / large TVL

### Condtions 

- Cumulative operator rewards are high enough, so that if network capacity is full the operator rewards is so high that it attracts new capital into the system 
	- e.g. full capacity -> Operator has 50% APR on his collateral
### RpS (Rewards per Share) Static pro rata rewards 
NOs get rewards based on num. shares they operate


- healthy $ratio = s_a/s_p$ (?0.9) must be maintained for network to function properly, deviations to both side are detrimental.
	- IF $s_a \ll s_p$ (network has large amount of unassigned shares)
		- effect 
			- centralizing effects due to lottery mechanism - high variance in real vs expected profits 
				- inability for small NO to participate, if share are distributed randomly, as there is not much chance they will receive any.
					- $P(shareAssignment)$ probability of share assignment is low 
		- self correcting? -> No
	- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
		- effect 
			- attacker can easily game the system, fishing for new validator shares by flooding the system with large number of nodes most of which could be depreciated. 
		- - self correcting? -> No
	- marginal cost of operating +1 validator share is negligible


- Problems 
	- rewards do not adjust to the market demand. This would probably result in too many or too few operators in a long term 
		- solution
			- some kind of dynamic pricing (explored below)  
	- NO floods network with many operators / large TVL
		- this results in much lower profitability for small to medium NOs who potentially will leave the system 



### RpS (Rewards per Share) Dynamic pro rata rewards 

NOs get rewards based on num. shares they operate. The reward per share is dynamic, depending on all unassigned shares ($s_u$) in the network from which Operator's shares are deducted. The deducting is necessary to combat conflicting incentives ( see "Creates inverse incentives" section below).

e.g. 
1. RpS 5%APR at $s_u$ = 400, 
2. more collateral comes into system $s_u$ = 800 -> RpS -> 4%APR for all shares in the system
3. 


- healthy $ratio = s_a/s_p$ (?0.9) must be maintained for network to function properly, deviations to both side are detrimental.
	- IF $s_a \ll s_p$ (network has **large network capacity(randomness)** amount of unassigned shares)
		- effects
			- centralizing effects due to lottery mechanism - high variance in real vs expected profits 
				- inability for small NO to participate, if share are distributed randomly, as there is not much chance they will receive any.
					- $P(shareAssignment)$ probability of share assignment is low 
		- self correcting? -> Yes
			- large amount of $s_u$ lowers operator profitability, discouraging new shares to the enter the system and / or collateral to exit, resulting in pushing the ratio up
				- possible problem
					- attacker can grieve the network by flooding the network with large TVL, if he can muster large collateral
						- possible solution
							- have min. amount of rewards in the system, so that honest operators are still profitable, do not leave the system
								- ? is this possible?
								- if this min. amount is too high, the self correction does not work. -> this should not be the case, we can see what is the profitability of the competition can make educated guesses 
			- 
	- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has **low network capacity(randomness)** -> low amount of unassigned shares)
		- effects
			- incentive to start gaming the system, fishing for new validator shares by flooding the system with large number of nodes most of which could be depreciated. 
		- self correcting? -> Yes, ONLY if base RpS is higher than required by the market
			- small amount of $s_u$ gives operator the highest(base) profitability (this level of profitability needs to be incentive enough for new collateral to enter) , encouraging new shares to the enter the system, resulting in pushing the profitability back down to equilibrium. 
			-
- assumptions
	- marginal cost of operating +1 validator share is negligible

- ? what is the difference in effects between this and RpC? 
	- - lottery mechanism discouraging small NOs remains 
	- ~ network flooding is not directly profitable, the attack is still viable, but takes time and does not profit the attacker directly. 
		- network flooding will have to be addressed of rewards alloc. mechanism
	- 

- Problems 
	- attacker floods network with a large collateral 
		- lowers the profitability for everyone in the network, potentially with no / low cost 
			- ? is this the same as with RpC? 
				- difference 
					- attacker must actually operate shares in order to gain from this
					- network flooding does not seem directly profitable 
						- 
		- ? does this model offer benefits when compared against RpC? 

	- NO floods network with many operators / large TVL
		- this results in much lower profitability for small to medium NOs who potentially will leave the system 
	- Creates inverse incentives 
		- NO by increasing $s_u$, increases his probability of share assignment, but decreases his profitability
			- weird incentive 
				- larger operator must optimize between depositing large amounts of share into the network giving them better chance of getting a new share, but decreasing their probability
			- fix 
				- NO's $s_u$ do not count towards total $s_u$ for the share calculation 
					- effects 
						- different NOs have different profitability at the same level of $s_u$. 
						- attack 
							- griefing ->t NO deposits large amount of col. decreasing the rewards for others
								- ? is this an issue? 
									- only if NO can effectively game this, withdrawing / depositing col. at will 
										- -> another reason to have warming up + cooling down periods
- Questions
	- where does the extra profit not paid to NOs go? 


### RpC (Rewards per Collateral) Dynamic pro rata rewards 
Collateral at Stake rewards. NOs get rewarded for CoS on pro rata basis 

eg 

$O_1 = 10eth$

$sum(O_n) = 1000eth$ -> operators 
- distributed to all potential shares 
	- market determines Single operator rewards


- dynamics 
	- if more TVL enters Operator set 
		- reward for every piece of TVL goes down 
			- -> single operator rewards go down 
			
- rewards per $s_p$ 

- 

	- 

90000 -> stakers 




- Benefits 
	- **System finds equilibrium on its own** 
		- system reacts dynamically to the new TVL coming to the system, increasing rewards for operators incentivizing new ones to joint. 
		- NO rewards are determined by the market, don't need to be guessed right 
	- No preferential treatment for incumbents, everybody is on the same footing 
	- no variance in reward distribution 
		- more fair reward allocation to all operators 
	- better alignment between Operators <> Network  
		- better reflects network requirements 
			- $s_p$ reflect how much TVL can network absorb, this operating potential is ultimately the service operators are providing to the network 
		- better reflects operator investment 
			- random chance & network status does not play role in their rewards 




- Potential issues 
	- rewards change more dynamically for NOs since new TVL effects are felt right when it enters the system as compared with RpS where the reward change on the share assignment 
		- solution
			- hold NOs true to their promised collateral 
	- Potentially leads to nodes being spun up / shut down as demand for divETH changes 
		- Not true If marginal cost of continuing running the node is minimal (this should be the case) operators would not care about continuing running the node. `?shamirQ` do we have more info from the operators 
	- NO floods network with large TVL (Not specific to RpC, but different effect)
		- NO gets large portion of overall network rewards, with understanding they will need to operate only a very small subset of the TVL
			- Simply having a network view NO knows how much operation they will need to undertake, so they are safe to overpromise TVL
					- **? what is the actual cost of operation of additional shares?** -> if it is close to 0, this incentive is irrelevant, as the rewards are paid mostly for CoS, not actuall operation. 
			- Possible solution
				- ? have `if(share_assigned):` condition to actually pay out the rewards? Accruing rewards, but their payout is conditional on actual share assignment
					- that way rewards are actually added to operator balance only once they have been assigned & successfully operated shares 
					- effect - still keep the payout of the rewards conditional to share assignment but makes their amount not dependent on the time of assignment.   
				- have a stable + variable reward part 
				  compromise solution guaranteeing some income for NOs 
					- Positives 
						- Stable income for NOs 
						- Operator set is more stable 
					- Negatives
						- System incumbents are favored

	
	These negatives stem mostly from the variance in the reward received, this could be addressed by DIVA token reward boost at the beginning stages of the protocol while system is not in a long term equilibrium



### Hybrid solution 

- RpS in ETH + RpC in Diva 
	- desired effects 
		- makes situation less worse for small NOs 
		- can offset large sudden changes in the ratio at the beginning stages at the operation while DIVA is available for allocation


### Rewards allocation Dynamic vs Static 

There are two axis on which opertor rewards could be distributed. First is rewards division between stakers and operators **(stakers/operators**, currently 10 / 91) and the second could be division of operator rewards pool() amongst active operator shares(**operator/operators**, currently translated into static RpS). 

- rewards pool() = x 
	- x shares rewards allocated between the shares 
	- some allocaton to unutilized shares -> $s_u$(alloc)>$s_p$
	- allocate shares based on (alll operators potential shares)
#### stakers / operators rewards (operator / operators -> static)
##### static (default)
This is currently static. Operator rewards are determined by $assignedShares * RpS$ and $RpS$ is determined by $CM$(Capital Multiplier) based on what $CollateralPerShare$ level the network deems acceptable. The issue is that the system is either overpaying or underpaying for operators' services (let's hope former is the case).

- IF $s_a \ll s_p$ (network has large amount of unassigned shares)
	- meaning
		- network has large amounts of unassigned shares i.e. it is overpaying for operator services
	- effect
		- incumbents are heavily favoured, new operators have problem getting new shares 
		- large variance in share allocation for operators
			- small operators wait a long time to get shares to operate i.e. much smaller expected profits for small operators  
- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
	- meaning
		- network has almost no unassigned shares i.e. it is underpaying for operator services
	- effect
		- loss of randomness in share distribution
		- network cannot grow 
	- 

##### dynamic
Conversely the system could target $s_a/s_p$ ratio e.g. to be 0.95(possible only under RpC paradigm). The idea behind this is that system would be self adjusting increasing distribution of rewards to operators if the ratio is below the target and decreasing when it is above, letting the market forces decide what is a good $rewards_{operators} / rewards_{stakers}$  ratio. 

- IF $s_a \ll s_p$ (network has large amount of unassigned shares)
	- meaning
		- network has large amounts of unassigned shares i.e. it is overpaying for operator services
	- adjusting mechanism
		- in next period, $rewards_{operators} / rewards_{stakers}$  ratio will be adjusted (i.e. operator reward will be lowered)

- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
	- meaning
		- network has almost no unassigned shares i.e. it is underpaying for operator services
	- adjusting mechanism
		- in next period, $rewards_{operators} / rewards_{stakers}$  ratio will be adjusted (i.e. operator reward will be increased)


- issues 
	- adds complexity 
		- solution
			- DAO could have a process to change this manually 
				- e.g. every quater based on the average  $s_a/s_p$ ratio, would increase / decrease operator rewards by max 0.5%
				- this is an issue if DIVA holder set is Operator dominated
				- adds governance attack vector
					- solution 
						- there could be public rules set forth by the DAO based on which it would change this ratio, creating an explicit social contract. 
				- requires governance to change
	- hard to determine what should be the delta of change + control mechanism  
		- solution
			- manual adjustment, at the beginning possibly more automatic one later

#### operator / operators rewards (stakers / operators rewards -> static)
##### static (default)
There is $x$  (7% currently) rewards that goes to operators. The current rewards are allocated statically per shares operated `?shamirQ` (RpS). This is potentially problematic as it does not incentivize network to have any buffer in terms of unassigned shares. The network equilibrium could be that almost all shares are assigned and in the limit $\lim_{s_a/s_p \to 1}$. If so, in practice it may result in significant loss of randomness and makes the network volnurable to **share fishing** descirbed above. 

##### dynamic 

If it were the case that operator rewards are distributed to all operators on pro rata basis based on their CoS (RpC paradigm) this would result in a self correcting mechanism that would find and equilibrium on its own.  
i.e. CoS would be entering the system while the marginal operator profits are higher then the costs. Since the profits determined by the amount of staked ETH in the system, the rewards for individual operator would go down until equilibrium is found. This only works if operator rewards are in fact high enough to attract new unassigned collateral. If the rewards are not sufficient the rewards will be the same as under static rewards allocation paradigm. 


- IF $s_a \ll s_p$ (network has large amount of unassigned shares)
	- meaning
		- network has large amounts of unassigned shares i.e. it is overpaying for operator services
	- adjusting mechanism
		- new operators keep entering the system until $marginalOperatorProfits = marginalOperatorCosts$
	- effect 
		- this ratio ($s_a / s_p$) will find & keep equilibrium, operator profits are constant & determined by the market the  $s_a / s_p$ ratio is determined by $rewards_{operators} / rewards_{stakers}$ ratio


- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
	- meaning
		- network has almost no unassigned shares i.e. it is underpaying for operator services
	- adjusting mechanism
		- system behaves as if under RpS paradigm, there is no Operator profit adjustments as there is not unused collateral in the system that would dilute operator rewards. 
	- effect 
		- since the mechanism is not adjusting the system, it has no effect and system defaults to operator / operators -> static case


#### operator / operators rewards -> dynamic (stakers / operators rewards -> dynamic)
This would be the joining of the mechanisms described above. **stakers / operators -> dynamic** could be done over longer periods (1/2 Quaters) thus could be potentially done manually and would target ratio ($s_a / s_p$). Higher the $rewards_{operators} / rewards_{stakers}$ ratio the lower $s_a / s_p$ ratio would be as more rewards to operators would increase the $s_p$. They are directly inversely correlated. The operator rewards would be fully determine by the free market and would tend to stay find equilibrium. 

One big advantage is that operator expected profit may and would be not be constant in time as operating DIVA node gets more derisked and streamlined. This mechanism adjusts automatically and it would result in lower $s_a / s_p$ ratio, which results in better randomness in the system and informs the system that it can safely reduce operator rewards. Of course the mechanism is able to adjust in the other way as well. 


### Node performance 
How to track node performance? 

Currently sampling operator performance few times a day
	- shamirQ 
		- ? what is the actual implementation / mechanism for this? 

- RpC paradigm
	- how to treat nodes with no performance? 
		- base case 
			- average operator rewards 

- Dealing with lazy nodes 
	- **punish bad performance** 
	- reward good performance (fulfills performance goals)
		- social reward? 
			- NFT badges -> bragging rights 
	- ? rewards exceptional performance (defined by 10% highest percentile of operation)
		- No, does not make sense from incentive perspective 
		- ? Centralizing force 
			- disadvantages nodes with no shares 



### General observations

#### Genesis
- it is problematic if we have one / few large TVL operator who dominates the pool 
	- problem under (RpC)
		- The Whale NO can simply reward starve other NOs and slowly overtake the network
	- solution
		- -> perhaps have some public pledge that no NO will contribute more than 20% of overall network collateral? 
		- -> have many large NOs in the system at genesis (ideally doxxed), thus increasing required TVL for the attacker thus lowering the chance of attack  





