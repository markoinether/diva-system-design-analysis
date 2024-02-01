# Diva keyshare price analysis

## Objective 
Find what should be the CpS bounds and how to get to them

- ? what is the minimal CpS? 





### Bounds 

$CollateralLevel$ = what is the cost of controlling full validator as a ratio. e.g. if CL = 0.25, the cost is 4x lower, which is the current case for rocketpool.
$CollateralMultiplier$ = what is the multiplier by which we can lower collateral thanks to the system randomness? i.e. CM = 1 does assume no randomness in the system.
$ShareVisibility$ = how many shares are visible by the network as belonging to the attacking operator(s) as a ratio from of all shares. i.e. SV = 0.5 means that network can attribute 50% of attacker controlled shares to the attacker.   

#### Lower 
$validatorCollateral/shareTreshold/(CollateralMultiplier*ShareVisibility)*CollateralLevel$ ->

- $32/11/(1*1)*(8/32)=0.\overline{72}$ ETH
- $32/11/(1*1)*(2/32)=0.\overline{18}$ ETH


This gives the same level of security as competition and assumes zero randomness in the share distribution. We can assume SV = 1 as we can we get full view of the attacking validator and the CM = 1

#### Upper 

$validatorCollateral/shareTreshold/(CollateralMultiplier*ShareVisibility)*CollateralLevel$ -> $32/11/(20*0.5)*0.25=0.0\overline{18}$ ETH 

-> 0.32 per Validator, this cannot cover slashing

- ?what is the visibility + multiplier at 2 eth validator? 
-
- prada 
	- more tickets, more chance to have full validator 
	- lot of collateral comes to the network at one time
		- they need >60% of tickets in any round 
			- deposits 1000 eth suddenly 
				- solutions 
					- ? limit voting power of NO
					- have min limit on $ks_u$ in each round (on the network level)
						- IF round has less then 1000 $ks_u$ validator is not assigned 
							- reason - if the staker comes with large collateral it is easy to hunt for new shares even with small collateral
						- effects 
							- attack of hunting for shares is not impossible but more costly, attacker needs to have over 70% of all $s_u$ in the given round
		- slashing 
			- **max uncorrelated slashing** 
				- 1 - 2 eth 
					- double check 
					- 

The upper bound is determined by **CollateralMultiplier** and **ShareVisibility**. This assumes Atacker controls no more than 40% of the network shares at any given round, the distribution of shares has the best randomness and the network has 50% visibility of the attacker-controlled shares. 

### Ideas 

- try to analyze worst possible case under different network topologies 
	- assumption 
		- we know identity of many large players that we assume to be non-attacking
	- we could treat all other nodes as adversary (useful if we can identify 50+% of the network)
		- depending on the assumption of honest nodes in the system it can give us good bound on the attacker max leverage / network control 
- ? have variable collateral requirement based on $s_u$ in any given round? 
	- seems really messy & impractical 


- We could start at the lower bound of keyshares 
	- advantages 
		- we see / can analyze $s_u$ in each round
			- based on this we can adjust the multiplier 
### Takeaways 

The upper bound hinges upon **CollateralMultiplier** and **ShareVisibility**. 

- CollateralMultiplier
	- is determined by randomness in share distribution 
		- the better agregate randomness can be assured the higher CM we can take 
			- NOTE - we care about aggregate, one validator round could be without randomness 
			- -> we need to incentivize network potential capacity ($s_a \ll s_p$)
			- -> we should encourage (or at least not discourage) small NOs from joining the system. 
			- ? can we incentivize particular operators to always have some spare capacity?
				- prob. not, thinking about operators as distinct entities opens the door to gaming the system 
- ShareVisibility
	- is determined by how many operators attacker controls
		- -> we need to make it very costly for agents to run more operators
			- inherenet tradeoff between permissionless nature & sybil resistence 
				- 

### Analyzing cost of attack 

Analyze what is the most efficient attack of acquiring shares for the attacker, examine different operator collateral curves. 

- $CollateralMultiplier$ 
	- focus on 
	- what is the cheapest way for attacker to break randomness thus get validator treshold cheaply? 
		- under optimal strategy what is his cost? 
			- -> naively, he would setup operators with one validator share 
	- analyze 
		- look at the share allocation from operator perspective
			- -> If I hunt for validators, what is the best ratio of controlling shares vs all shares I can get? How much better / worse is it if shares are allocated based on operator entity and not on collateral? 
	- takeaways 
		- 
- $ShareVisibility$
	- ideal case -> 100% 
		- Every Agent  controls only 1 operator 
		- -> analyze how costly is it for attacker to operate more than 1 operator 


### Share allocation analysis 

- set initial conditions 
	- how many honest operators? what collateral? 
- model how much collateral / operators would attacker need to deploy 


- every validator share distribution is an independent event 

- let's assume 


### Dynamic share allocation analysis

This analysis looks at random allocation of share in rounds, this is how should the final allocation of shares work. The code can be seen in a file `cluster_modeling_many_rounds.py` in this repo https://github.com/markoinether/cluster-modelling 


#### Results
The result is the same as in one round modelling, i.e. the $shareControl / networkControl$ ratios are the same. To be more exact this ratio directly translates to the probability of controlling a validator in a particular round, e.g.  if $10\%\ networkControl$  $=> 50\%\ shareControl$, it is also true that $10\%\ networkControl$  $=> 50\%\ P(validatorControl)$.


#### Implications 
The main implication is that in any round an attacker can control large majority of shares (more than $\approx 72\%$) of unassigned shares $s_u$ the $CollateralMultiplier$ is less than 1 thus it is cheaper gain control over the validator than without DVT. In the extreme case, at a  $\approx 88\%$) of unassigned shares $s_u$ he is practically guaranteed to have control over the validator.

##### Takeaways 
We need to make sure that the average of attacker's probabilities $\overline{P(validatorControl)}$ is as low as possible. this average directly implies $CollateralMultiplier$ we can use in calculating min. share price. 

**Note:**  Attacker can strategically choose the rounds to participate in, if we do not have mechanism to prevent this in place. We thus need to taken into account the average of the lowest 10% percentile or similar metric to calculate useful $CollateralMultiplier$ for the network. 

- -> Introduce a mechanism that disallows operator to cherry-pick validator rounds to participate in.   
	- We could have a $Min(s_u)$ condition for the val round to be initiated -> this would make it very costly for the attacker to have
- -> Incentivize $s_u$ 



### Cost of additional Operator $c_{o+}$

- **? What is the disincentive to launch new operator?**  -> What is the additional cost of running an operator? 

Cost of additional operator is important, since it quantifies agent's disincentive to launch a new operator.  Can be thought of as a cost of running additional operator if we are taking the view of an attacker wanting to attack the network. 

Operator cost can be thought of as a function with properties described below. Since cost-per-share is constant after operator acquires $k$ shares operators  costs at any point after $k$ could be described as $c_{o}= s*c_s +c_{o+}$ where $c_{o}$ is final operator cost $s$ is number of shares and $c_s$ is cost per share and $c_{o+}$ is the additional cost of running an operator. 


**Cost function**

properties:
- function is monotonically decreasing, up to share $k$ after which it is flat 
- it has a plateau period after which it becomes horizontal 
- $k$ is a pivotal share, after which all shares cost the same. 
	- We can take integral between 0 and $k$ and deduct the rectangle defined by the $f(k)*k$ or any other larger point.



![B1hhs1Z.jpg](https://i.imgur.com/B1hhs1Z.jpg)
operator cost calculation: 
- can be calculated by as an integral of this fn 
- **observe:**
	- this integral is always "triangle" plus "rectangle" and can be calculated as such 
		- "triangle" -> integral minus rectangle 
		- "rectangle" -> $f(k)*k$ where k is pivotal share or larger 
	- this "triangle" defines how costly is it to spin up a new operator instead of just adding shares to a new one




#### general calculation $c_{o+}$
 $$c_{o+} = \Big(\int_{0}^{m} f(x) \,dx\Big) - \Big( f(m)*m \Big), \forall x,m \geq k$$


#### Questions 
- ? why to have this curve convex or concave? 
	- convex
		- the share price goes down **faster than linear**
	- concave
		- the share price goes down **slower than linear**