# Diva share distribution analysis v2

- [[#Overview|Overview]]
- [[#Why max randomness|Why max randomness]]
- [[#Cost of corruption (CoC)|Cost of corruption (CoC)]]
	- [[#Cost of corruption (CoC)#Analyzing CoC Cost of corruption|Analyzing CoC Cost of corruption]]
		- [[#Analyzing CoC Cost of corruption#Perfect randomness & full validator set|Perfect randomness & full validator set]]
			- [[#Perfect randomness & full validator set#Overview|Overview]]
			- [[#Perfect randomness & full validator set#Results overview|Results overview]]
			- [[#Perfect randomness & full validator set#Results implications|Results implications]]
				- [[#Results implications#Assuming  CoC == 1|Assuming  CoC == 1]]
				- [[#Results implications#Collateral multiplier under different levels of network share control|Collateral multiplier under different levels of network share control]]
				- [[#Results implications#Reason about & Optimize for|Reason about & Optimize for]]
				- [[#Results implications#Possible solution|Possible solution]]
- [[#Collateral at Stake (CoS)|Collateral at Stake (CoS)]]
- [[#Shares allocation|Shares allocation]]
	- [[#Shares allocation#definitions|definitions]]
	- [[#Shares allocation#Obeservations|Obeservations]]
		- [[#Obeservations#Case 2 examples|Case 2 examples]]
	- [[#Shares allocation#Attacks|Attacks]]
		- [[#Attacks#share fishing|share fishing]]
			- [[#share fishing#Solutions / Improvements|Solutions / Improvements]]
		- [[#Attacks#share assignment|share assignment]]
		- [[#Attacks#Aim for|Aim for]]


## Overview 
This goal of this analysis is to analyze the share distribution in the system. Why it is important to strive for max randomness, what are the important metrics to optimize for and what are the possible attack vectors and their mitigation.



## Why max randomness 
By maximizing randomness in share distribution, meaning making the probability of share assignment directly proportional to uCoS (unassigned Collateral at Stake)  we are making the validator control (treshold of shares) the most costly. 

## Cost of corruption (CoC)
How much does it cost on average to gain control over the validator? 
The primary way in a staking protocol for an attacker to cause harm is to take control over the validator. Two main attack vectors were identified (Voluntary slashing + MEV stealing), both of which depend on attacker taking control over a validator. More on this in [[Diva system critical issues analysis]].


The best that can be done is to analyze and maximize the cost of corruption. This would also inform us regarding what should be the required CpS(Collateral per Share) and quantify how costly thus likely the network attacks are under various collateral sizes. 

**Helpful heuristic:**

$Cost(ValidatorTreshold) \approx ValidatorEffectiveBalance$ 

To try to achieve this level of security makes intuitive sense as the cost of attack for the attacker would be roughly equal to the harm to the network. There are important caveats to this as a rational attack would profit by shorting the protocol token, so the attack could still be profitable. However this would make it currently 4x more costly than competition.  

**NOTE:**
Rocket Pool currently requires 8eth collateral, making the CoC $1/4$ . By design they need to require <32ETH. They haven't had an issue with this size of collateral thus far but there hasn't been a PSA(Premeditated Slashing Attack) thus far and all of their analysis addresses accidental slashing only. It is in the realm of possibility to see it in the future as it could be quite profitable. More on this [[Diva system critical issues analysis#Premeditated / Voluntary slashing]]

### Analyzing CoC Cost of corruption

#### Perfect randomness & full validator set
Modelling CoC under different levels of share control assuming perfect randomness in share distribution as well as all shares are distributed in one round. 

##### Overview 
The model samples validator shares at random and checks how much validators will the attacker controls.

Neither of these assumptions are realistic but give us a good benchmark to aim for. All the subsequent analysis where we model the actual share distribution and the attack vectors can be compared to this benchmark. 

For implementation see `cluster_modelling.py` and the output for various scenarios. 

**DVT breaking point**
The ratio of the controlled shares at which controlling shares gives you control over the same num. of validators compared to controlling validators directly without DKG. In our example it is ~ 66%. After this ratio it would have been in fact better if system did not use DKG. 

##### Results overview
- What portion of network validators attacker controls at various amounts of network shares? 
- what is the breaking point until which DVT is beneficial?
	- 
	- **40% share control - Target** 
		- ~2% network control, negligible 
	- 45% share control - Still good
		- ~5.6% network control 
	- 50% share control - Still good
		- ~10% network control 
	- 60% share control
		- ~30% network control
	- 70% share control
		- ~66% network control, break even 
			- **from this point DVT is detrimental**  
	- 80% share control
		- 90% network control
	- 88% share control - **full network control**
		- 99% network control



##### Results implications

######  Assuming  CoC == 1 

Let's set the base case to 100% CoC. This is a conservative assumption since competition uses ~25% and less. 
The caveat with this model is also that only a small portion of attacker-controlled shares are observably attacking the network (similar to competition). Ideal obfuscation mechanism of the attacker is to own shares by as many operators as possible which should be discouraged. 

###### Collateral multiplier under different levels of network share control 

**<40% share control** 
- cost of corruption is up to 20x collateral (40/2)
	- -> NO can operate up to 20x his collateral
		- -> $CollateralMultiplier = 20$
			- 32*20= 6400 eth to 1 val
			- rocketpool -> val/4 
				- 8 =32/4 eth to 1 val
					

**<45% share control** 
- cost of corruption is up to 8x collateral (45/5.6)
	- -> NO can operate up to 8x his collateral
 		- -> $CollateralMultiplier = 8$ 
 
**<50% share control** 
- cost of corruption is up to 5x collateral (50/10)
	- -> NO can operate up to 5x his collateral
		- -> $CollateralMultiplier = 5$ * 4 
		- if 1 share is worth 2eth 
			- 32/20 = 1.6 / 16 = 0.1

The **CoC hinges on the attackers ability of hiding the ownership** of non-attacking shares (those that are a part of other clusters) or the lack there of. 

$CoC =attackerSharesValue * shareVisibility * CollateralMultiplier$

CoC under <40% share control with 10% share visibility 

$CoC =attackerSharesValue * 0.5 * 20 = attackerSharesValue * 10$ 
	- These results are still good, but this is under perfect randomness, the question will be how close could we get to it. 
###### Reason about & Optimize for 

**attacker's share visibility** - if this were 80% we are golden. Even 10-50% is great. The base & worst case is that only actively attacking shares are attributable to the attacker. 


? What attacker share visibility can we realistically aim for? 
-> ? How can we discourage creation of small operators? 
	- PpS (Price per Share) could be large for small operators
	- ? add some opt-in identity mechanism that home stakers could use to avoid lower profitability for them? 
	- ? create staker collectives? (collectively slashable if attacking the network) - (EthStaker collective, rocketpool collective etc.) will it result just in blind opt-in?
		- the collective controls who can join in, is this sufficient? 
	- have a minimal non-working collateral on per-operator basis? 
		- this would reflect the added cost each operator adds to the network 
		- - discourages small operators 

###### Possible solution 
 -> have most of the network shares attributable (pseudo-anonymously) to various parties. explored more in the next section. 


## Collateral at Stake (CoS)

Collateral at Stake - Amount of collateral at stake by a specific Operator. 
This is the main mechanism ensuring operator good behaviour. 


- Have **as close to random share distribution as possible**. This is the holy grail of security
	- with 11/16 share, if perfect distribution of shares were to be achieved the security benefits are unprecedented see modeling above 
		- if attacker controls 50% of all validator shares he will control only 10% of all validators.  
	- -> all deviations from randomness are venues to be exploited 
- avoid
	- preferring new & empty nodes before the ones in the system
		- this would lead to perverse incentive of launching new nodes instead of just adding collateral to the existing ones 



## Shares allocation 

### definitions 
$s_a$ - active shares - shares already active within the network 
$s_p$ - potential shares - all shares that the network can potentially support (including active ones) based on locked collateral   
$s_u$ - unassigned shares - $(s_p-s_a)$ shares that could be potentially allocated based on available unallocated collateral   


If protocol cannot presume $1 entity  \leq 1 operator$, the best it can do when calculating the probability of the share assignment is to to assigned it based on operator's unassigned shares.
$P(OperatorShareAssignment)$ = $s_u(operator)$ $/ s_u(all)$

### Obeservations
**NOTE:** All other share allocation mechanisms are strictly worse from the randomness perspective. 

General rule: 
All share allocation mechanisms which gives any preferential weight to having same number of shares distributed amongst two or more operators has worse randomness properties. There exists at least some situations under which it is more advantageous for the attacker to control multiple operator his costs outweight his benefits. While Attacker's costs are known his expected profit from spinning up another operator is unknown.  


igreater probability of share allocation $P$ to 
are strictly worse from the randomness perspective. 

**Reasoning:**
There is always cost $c_o$ connected with running an operator. Let's say there is a cost of $c_{o+}$ of running additional operator. Thus if this $c_{o+}$ is lower than the profit from obtaining additional probability of validator control it is rational for an agent to launch a new operator. 


Cases
1. Probability $1/n$, for $n=numOfOperators$ 

- attacker can flood the network with new operators by bearing additional collateral requirements defined as: 
	- $c_{o+}*numOfOperators$ 

2. Probability $P=m/n$, $m=numOfUnassignedShares$, $\forall m<x(m=m),$ $\forall m>x(m=x)$, $x=maxVotingPower$  $n=numOfOperators$ 
	Probability is calculated based on $s_u$ up to certain number $x$, after which it no longer increases.

- $x$ defines max effective operator balance for the attacker 
- IF $m$ -> small
	- the system tends to effectively converge to case 1
- IF $m$ -> big 
	- system tends to converge to case 3
- unintended consequences 
	- let's assume most large operators are honest and obide by the protocol rules. After they reach the limit $x$ of $s_u$ no additional new collateral increases their probability of being allocated a share. If an attacker exists for whom this level $x$ is not prohibitive, he gains advantage by launching multiple operator and his cumulative probability $P(validatorControl)$ is higher than his collateral. 
- observations
	- Maximum operator probability($x$) is independent from the additional cost of running next Operator ($c_{o+}$ ), it however determines how many operator would attacker have to run in order to attack the network. The formula for the additional cost of attack is $$\frac{target(u_a)}{x}*c_{o+}$$ where $target(u_a)$ is attacker's target unassigned shares. This is on top of the minimal the minimal cost of unassigned shares $cost(u_a)$. 
	- 
	- It does not matter how large is $x$ only how large
	- Attacker optimizes for -> price per unit of probability gained 

3. Probability $1/n$, for $n=s_u$ 
	This is the base case that makes no assumptions about operators in the system


-> if 100 shares is the max voting power, what is the cost of attack? 

if you 5000 eth 
1. create 5 operators
2. wind down operators as my shares get allocated 

The problem is further worsened if $Profit_{operator}$ is a calculated as a function of his active shares $s_a$ rather than his potential shares $s_p$. If this were the case every rational agent would try to maximize his chances to capture as many shares as possible. 

#### Case 2 examples 

Cost of validator 
- -> 3.2 -> 1.6 per validator cost 

- linear curve  $f(x)=\frac{1}{n}\cdot x\ +m$ 
- $k$ = 100
- $f(1) = 3.2/16 = 0.2$ 
-  $f(k) = 1.6/16 = 0.1$ 

additional cost of validator $c_{o+}$ 
- $\big(f(1)-f(k)\big)*k/2$ -> calculating triangle 
- $(0.2-0.1)*100/2 = 5$

network topology 
- 5 large players above limit (70% of network)
- 10 medium between 50-100 shares 
- 20 small 10-50 
- 100 super small 1-10 
- -> voting unassigned shares 
### Attacks

In general we assume that attacker does not want to have large stake in the system. He is trying to maximize the impact he has with as little resources as possible. 

It is plausible that a large network stakeholder would be an attacker, although it is highly unlikely. Most attacks we have seen are attacks with limited resources (defi hacks) or extremely large potential payoff (UST depeg). 

**Takeaways**

- system should be robust in the sense that any advange is costly, to be more exact at least as costly for the attacker as for the honest player

#### share fishing
Attacker spins up momentarily large num. of operators to increase his chances to gain validator threshold. i.e. He could spin up 9 times as many operators as is the operator set before validator assignment. 

- ? how costly is it to do this in practice? 
	- ? can attacker have many dormant operators for this use case? 
	- 

##### Solutions / Improvements 
- prevent fast collateral updates
	- have a spinning up & cooling down periods, possibly fast withdrawal punishments 


- make probability of share distribution based on unassigned collateral at stake.
	- this is still gamable by attacker having access to large collateral, however the collateral needed to be deployed by him must be significant portion of cumulative network collateral. This is still strictly better than under one operator one vote paradigm. 


#### share assignment 

- probability of 

- ? Is share distribution with probability of $1/n$ per Operator with $n=numOfOperators$ problem? -> Yes 
	- paradigms
		-  $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
			- direct profit motive - NO
				- under this paradigm operators could be certain that their unutilized CoS will get utilized very soon, no direct profit motive to flood the network with operator instances (other than MEV steeling)
			- Indirect profit motive - Yes
				- ? no extra incentive to spin up additional operators? 
				- false 
					- Operator has incentive to spin up new instances, if he can achieve threshold control over a validator he can **steal MEV**
					- if Operator = Attacker he could game the share distribution + gain control over specific validators
		- $s_a \ll s_p$ (network has large amount of unassigned shares)
			- direct profit motive - Yes
				- under this paradigm operators have a (large) incentive to spin up multiple operator instances to capture network share & more profits 
			- Indirect profit motive - Yes (same as above)
				- Operator has incentive to spin up new instances, if he can achieve threshold control over a validator he can **steal MEV**
				- if Operator = Attacker he could game the share distribution + gain control over specific validators
			- Randomness is reduced and security deteriorates
			- Network load increases
			- Sophisticated actors(spinning operators automatically) get edge over other ones 

- healthy $ratio = s_a/s_p$ (?0.9) must be maintained for network to function properly, deviations to both side are detrimental.
	- IF $s_a \ll s_p$ (network has large amount of unassigned shares)
		- centralizing effects due to lottery mechanism - high variance in real vs expected profits 
			- inability for small NO to participate, if share are distributed randomly, as there is not much chance they will receive any.
				- $P(shareAssignment)$ probability of share assignment is low 
	- IF $s_a \sim s_p$ $=>$ $\lim_{ratio\to 1}$ (network has low amount of unassigned shares)
		- incentive to start gaming the system, fishing for new validator shares by flooding the system with large number of nodes most of which could be depreciated. 
	- marginal cost of operating +1 validator share is negligible



- have rounds of validator assignment? 
	- the reason is to prevent gaming new validator assignment by observing available node pool and spinning up opportunistically new nodes at exact times when few nodes are available for new validator assignment. These new nodes fish for validator shares.
		- ? is this reason warranted? 
		- This spinning up / shutting down nodes should be discouraged
			- in general honest NOs don't have incentive to quickly shut down nodes.   
			- -> require minimal operation time from each node, incentive would be penalty taken from collateral 
				- -> Clearly defines cost of short term nodes spinning
	- Assignment of shares in rounds -> Can it increase randomness? 
		- Rationale 
			- Avoid assigning shares under the conditions of low entropy / randomness in the system 
				- if $m$ shares are distributed between to $s_p$ potential shares if you have less frequent distributions where $n$, $s_p$ are larger, is it more advantageous? 
					- Difference in distribution
						- for one round the probability of assignment could be static(probabilty of share distribution stays constant for the whole round) or dynamic(probabilty of share distribution updates after each share assignment) , if static it is in fact different. 
							- ? is there an effective algorithm to do these dynamic distribution rounds? 
						- ? do we currently have static
						- ? how does the share assignment currently work?(ask prada)
		- Rounds could have threshold conditions
			- Min number of available nodes 
			- min ration of `shares_to_distribute` / `available_nodes`



#### Aim for

- have a large TVL at genesis of multiple non-colluding parties 
- **operators probability of share assignment should be equal to his unused CaS** 
- prevent quick entries & exits of CaS into the system 

