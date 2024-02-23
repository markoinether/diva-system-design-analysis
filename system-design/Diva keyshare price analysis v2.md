# Diva keyshare price analysis v2

- [[#Objective|Objective]]
- [[#Mechanims 1 - Heterogeneous cost of shares|Mechanims 1 - Heterogeneous cost of shares]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Motivation|Motivation]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Bounds|Bounds]]
		- [[#Bounds#Lower|Lower]]
		- [[#Bounds#Upper|Upper]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Ideas|Ideas]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Takeaways|Takeaways]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Analyzing cost of attack|Analyzing cost of attack]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Share allocation analysis|Share allocation analysis]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Dynamic share allocation analysis|Dynamic share allocation analysis]]
		- [[#Dynamic share allocation analysis#Results|Results]]
		- [[#Dynamic share allocation analysis#Implications|Implications]]
			- [[#Implications#Takeaways|Takeaways]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Cost of additional Operator $c_{o+}$|Cost of additional Operator $c_{o+}$]]
		- [[#Cost of additional Operator $c_{o+}$#general calculation $c_{o+}$|general calculation $c_{o+}$]]
		- [[#Cost of additional Operator $c_{o+}$#Questions|Questions]]
	- [[#Mechanims 1 - Heterogeneous cost of shares#Effects|Effects]]
- [[#Mechanism 2 - max operator votes limit|Mechanism 2 - max operator votes limit]]
	- [[#Mechanism 2 - max operator votes limit#Motivation|Motivation]]
	- [[#Mechanism 2 - max operator votes limit#Unintended consequences|Unintended consequences]]
- [[#Security properties|Security properties]]
- [[#Analyzing cost of attack under new paradigm|Analyzing cost of attack under new paradigm]]
	- [[#Analyzing cost of attack under new paradigm#Attacker's gains|Attacker's gains]]
		- [[#Attacker's gains#**Assumptions**|**Assumptions**]]
		- [[#Attacker's gains#Overview|Overview]]
		- [[#Attacker's gains#How much better voting power can attacker gain?|How much better voting power can attacker gain?]]
			- [[#How much better voting power can attacker gain?#Example|Example]]
			- [[#How much better voting power can attacker gain?#Exploring different network topologies|Exploring different network topologies]]
	- [[#Analyzing cost of attack under new paradigm#Attacker's extra collateral requirements|Attacker's extra collateral requirements]]
		- [[#Attacker's extra collateral requirements#**Assumptions**|**Assumptions**]]
		- [[#Attacker's extra collateral requirements#Overview|Overview]]
		- [[#Attacker's extra collateral requirements#What is the extra collateral requirement due to the necessity to launch new operators?|What is the extra collateral requirement due to the necessity to launch new operators?]]
			- [[#What is the extra collateral requirement due to the necessity to launch new operators?#Example|Example]]
		- [[#Attacker's extra collateral requirements#Exploring different max vote levels|Exploring different max vote levels]]
		- [[#Attacker's extra collateral requirements#Exploring different triangle sizes|Exploring different triangle sizes]]
	- [[#Analyzing cost of attack under new paradigm#Attacker's effective power (gains-costs)|Attacker's effective power (gains-costs)]]
	- [[#Analyzing cost of attack under new paradigm#Takeaways|Takeaways]]

## Objective 
Find what should be the CpS bounds and how to get to them

- ? what is the minimal CpS? 


## Mechanims 1 - Heterogeneous cost of shares 

This mechanism makes first share cost more than second, third or kth up to some number $k$ after which all shares cost the same. If a player were to run multiple operators instead of one, he would have to bear the cost of every additional Operator $c_{o+}$ analyzed below. 

### Motivation

- form of sybil resistance 
	- it should be less capital efficient to run multiple operators than a single one, thus discourage this behaviour by making it more costly to do so




### Bounds 

$CollateralLevel$ = what is the cost of controlling full validator as a ratio. e.g. if CL = 0.25, the cost is 4x lower, which is the current case for rocketpool.
$CollateralMultiplier$ = what is the multiplier by which we can lower collateral thanks to the system randomness? i.e. CM = 1 does assume no randomness in the system.
$ShareVisibility$ = how many shares are visible by the network as belonging to the attacking operator(s) as a ratio from of all shares. i.e. SV = 0.5 means that network can attribute 50% of attacker controlled shares to the attacker.   

#### Lower 
$validatorCollateral/shareTreshold/(CollateralMultiplier*ShareVisibility)*CollateralLevel$ ->



- $32/11/(1*1)*(1.1/32)=0.\overline{18}$ ETH => share price after $k$ 
	- it give 2.9 ETH per validator


This gives the same level of security as competition and assumes zero randomness in the share distribution. We can assume SV = 1 as we can we get full view of the attacking validator and the CM = 1

#### Upper 

$validatorCollateral/shareTreshold/(CollateralMultiplier*ShareVisibility)*CollateralLevel$ -> $32/11/(20*0.5)*0.25=0.0\overline{18}$ ETH 

-> 0.32 per Validator, this cannot cover slashing

- ?what is the visibility + multiplier at 2 eth validator? 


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
			- we can see total $s_u$ 
				- -> can calculate total collateral needed to be controled by attacker to control randomness 
			- we can potentially see what portion of $s_u$ are known entities
				- ? could be assumed to not attack or at least not collude with other entities? 
	- -> Sbased on this we can adjust the multiplier 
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

- **? What is the cost of launching additional operator?**  -> What is the additional cost of running an operator? 

Cost of additional operator is important, since it quantifies agent's disincentive to launch a new operator.  Can be thought of as a cost of running additional operator if we are taking the view of an attacker wanting to attack the network. 

Operator cost can be thought of as a function with properties described below. Since cost-per-share is constant after operator acquires $k$ shares operators  costs at any point after $k$ could be described as $$c_{o}= s*c_s +c_{o+}$$ where $c_{o}$ is final operator cost $s$ is number of shares and $c_s$ is cost per share and $c_{o+}$ is the additional cost of running an operator. 

- -> 3.2 -> 1.6 per validator cost 

- worst caste slashing 
	- 

**Cost function**

- start with 
	- $32/11/(1*1)*(2/32)=0.\overline{18}$ ETH => share price after $k$ 
		- this covers any losses that validator can incurr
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




### Effects 

- 
## Mechanism 2 - max operator votes limit 

This mechanism limits the number of shares that have a voting power at any given voting round to $m$. i.e. no matter how many $s_u$ unassigned shares an operator has, at any given round his max num. of "lottery tickets" is equal to $m$. 


### Motivation 

- prevent validator share centralization in any given round to few operators 


### Unintended consequences 

- under network condition of large $s_u$ motivates large operators to run multiple operator instances, which can be later combined into one. 
	- they temporary have 


- rational non attacking player has different strategy than honest players

## Security properties 

Let's analyze properties of having 

## Analyzing cost of attack under new paradigm

> for calculations see `diva_analysis` file and sheet `share_votes_analysis`

Here we analyze the cost of attack of this new mechanism, more concretely, the advantage dishonest player gains in terms of voting power under this new mechanism created from combining the the mechanisms analyzed above (Heterogeneous cost of shares) plus (vote limiting) against a base case which is uniform cost of all unassigned key shares. 


The question we are asking is: 
How costly is it for the attacker to break randomness? 
How much better capital efficiency can the attacker gain under this paradigm than under uniform cost-per-share? 

> NOTE: Cost here is in terms of collateral requirement, not necessarily the cost of attack


### Attacker's gains 

$s_v$ -  voting shares, shares which are considered for validator share allocation in any given round


#### **Assumptions**
- All non-attacking players are honest. i.e. Every non-attacking player controls only one operator.
- Attacker cannot easily wind down assigned shares $s_a$ in validators he does not control.  


#### Overview 
Attacker needs a certain amount for voting shares $s_v$ in a given round (~80% shares -> 90% validator control) at which his probability of gaining control of validator is reasonably high. He can take advantage of the fact that large amount of $s_u$ are non-voting.

> Caveat: There is another attack vector where attacker strategically winds down his shares that do not lead to a validator control. This in the extreme means that even a 5% chance of gaining a validator control is too high, as attacker cycles out of non-controlling shares and hunts down new shares 
> -> ?solution -> If Operator wants to remove collateral the process must be random. Winding down + warming up of collateral must be significant time periods. Having many small operators must be costly.  


#### How much better voting power can attacker gain? 

In the table below is the calculation of reasonable network topology with a power law distribution, where the network share of largest 5 players is cumulatively 70% of the network. 
It is important to note that attacker could strategically target the rounds in which the ratio of $s_u$ of these players is larger (they have more % of shares) making the attacker's collateral necessary to break randomness for the round smaller. 


##### Example 
| voting shares max | 100 |
|-------------------|-----|


| analysis of unassigned shares  $s_u$                                                            | num. of operators | average shares | total shares | % total shares | voting shares | % voting shares |
|-------------------------------------------------------------------------------------------------|-------------------|----------------|--------------|----------------|---------------|-----------------|
| - 5 largest players making up the majority of unassigned shares above limit (60-90% of network) | 5                 | 600            | 3000         | 69.6%          | 500           | 27.6%           |
| - 10 medium between 50-100 shares                                                               | 10                | 75             | 750          | 17.4%          | 750           | 41.4%           |
| - 20 small 10-50                                                                                | 2                 | 30             | 60           | 1.4%           | 60            | 3.3%            |
| - 100 super small 1-10                                                                          | 100               | 5              | 500          | 11.6%          | 500           | 27.6%           |
|                                                                                                 |                   |                |              |                |               |                 |
| together                                                                                        | 117               | 710            | 4310         | 1              | 1810          | 1               |
|                                                                                                 |                   |                |              |                |               |                 |
| **attacker's voting multiple**                                                                      |                   |                |              |                |               | 2.38121547      |
> for calculations see `diva_analysis` file and sheet `share_votes_analysis`


- **attacker's voting multiple** - ratio of total $s_u$ (base case) / and voting shares $s_v$ (new mechanism) 
	- if attacker optimizes for having the max amount of shares, his capital can have a significanly larger voting power than honest shares. This is because honest operators voting power is bounded by the max limit (they run only 1 operator) and attacker's is not (runs operators as needed to gain max voting power)



##### Exploring different network topologies

The effectiveness of this attack depends on the network topology, to be more exact, on how many honest shares from all shares are voting in any given round. This ratio changes based on the number of large players. 

Below is the table of variously strong power law distributions that could be plausibly expected, as defined by ratio of shares controlled by honest small operators (defined as having less than K shares), from spanning from 10% network share(high concentration) to 45% of network share(low concentration) . 

| Exploring attacker's effective share power                                    |             |       |       |             |             |       |             |       |
|-------------------------------------------------------------------------------|-------------|-------|-------|-------------|-------------|-------|-------------|-------|
| num. of honest large stakers (making up the majority of unassigned shares)    | 5           | 5     | 5     | 5           | 5           | 5     | 5           | 5     |
| % of funds of small stakers in the network (with less than Kth shares(100) )  | 10%         | 15%   | 20%   | 25%         | 30%         | 35%   | 40%         | 45%   |
| total shares                                                                  | 10000       | 10000 | 10000 | 10000       | 10000       | 10000 | 10000       | 10000 |
| voting shares                                                                 | 1500        | 2000  | 2500  | 3000        | 3500        | 4000  | 4500        | 5000  |
| attacker's voting multiple                                                    | 6.666666667 | 5     | 4     | 3.333333333 | 2.857142857 | 2.5   | 2.222222222 | 2     |


If the network has high concentration of shares with large stakers, attacker's voting multiple is really high >6. 



### Attacker's extra collateral requirements 


$s_v$ -  voting shares, shares which are considered for validator share allocation in any given round


#### **Assumptions**
- All non-attacking players are honest. i.e. Every non-attacking player controls only one operator.
- Attacker cannot easily wind down assigned shares $s_a$ in validators he does not control.  


#### Overview 


#### What is the extra collateral requirement due to the necessity to launch new operators? 

In the table below is the calculation of attacker's additional collateral requirement. It depends on two variables. The size of the cost triangle, and how many triangles are needed. 
These are in turn dependent on the delta of 1st and Kth share and what is the max num. of voting shares. 
It is natural to set voting power equal to the Kth share position. In such a case we need to count full triangles for all the shares $s_u$ attacker needs to control. 
If voting power were more than K, the triangles are less effective in preventing atacker overtaking the voting pool, (think having empty spaces between triangles you are summing). 

Alternatively max operator voting power could be less than K, resulting in the cost of attack being roughly the same, but the attacker suddenly needs less voting power, since the ratio of voting/unassigned shares go lower(think of summing polyhedrons instead of triangles, but fewer of them). It depends on the network topology by how much the ratio goes down, but these effects generally cancel out. 

Thus the main approaches to increasing this cost of breaking randomness: 
1. Making triangles larger -> increasing the delta of 1st - Kth share

##### Example 


| voting shares max | 100 |
| ---- | ---- |
| price of 1st share | 0.2 |
| price of kth share | 0.1 |
| kth share position | 100 |
|  |  |
| price of triangle (c_o+) | 5 |
|  |  |



| Attacker's extra collateral requirements  |                                                            |                                     |                                            |                     |                    |          |                                               |
|-------------------------------------------|------------------------------------------------------------|-------------------------------------|--------------------------------------------|---------------------|--------------------|----------|-----------------------------------------------|
|                                           |                                                            | ratio of targeted unassigned shares | unassigned shares targeted by the attacker | price of kth shares | price of triangles | together | additional attacker's collateral requirement  |
|                                           | attacker needs this amount of shares to attack the network | 0.8                                 | 9050                                       | 905                 | 452.5              | 1357.5   | 33.3%                                         |




**additional attacker's collateral requirement** 
-  This is the extra costs that triangles + voting power max impose on attacker optimizing for max amount of unassigned network shares


#### Exploring different max vote levels 

| Analyzing different amount of voting shares |  |  |  |  |  |  |  |  |  |  |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| analysis of unassigned shares  $s_u$ | num. of operators | average shares | total shares | % total shares | voting shares | % voting shares |  |  | voting shares max | 50 |
| - 5 largest players making up the majority of unassigned shares above limit (60-90% of network) | 5 | 850 | 4250 | 69.7% | 250 | 13.5% |  |  | price of 1st share | 0.2 |
| - 10 medium between 50-100 shares | 10 | 75 | 750 | 12.3% | 500 | 27.0% |  |  | price of kth share | 0.1 |
| - 20 small 10-50 | 20 | 30 | 600 | 9.8% | 600 | 32.4% |  |  | kth share position | 100 |
| - 100 super small 1-10 | 100 | 5 | 500 | 8.2% | 500 | 27.0% |  |  |  |  |
|  |  |  |  |  |  |  |  |  | price of triangle (c_o+) | 5 |
| together | 135 | 960 | 6100 | 1 | 1850 | 1 |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
| attacker's voting multiple |  |  |  |  |  | 3.297297297 |  |  |  |  |
| previous attacker's voting multiple |  |  |  |  |  | 2.595744681 |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
| multiple increase with 50% voting share reduction |  |  |  |  |  | 1.27027027 |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
| comparing cost difference between 2 paradigms |  |  |  |  |  |  |  |  |  |  |
| unassigned shares targeted by the attacker | voting shares max | price of kth share | price of one triangle | extra cost of triangles | cost of shares | additional attacker's collateral requirement |  |  |  |  |
| 10000 | 50 | 0.1 | 3.75 | 750 | 1000 | 42.9% |  |  |  |  |
| 10000 | 100 | 0.1 | 5 | 500 | 1000 | 33.3% |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
| additional cost ratio |  |  |  |  |  | 1.29 |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
| **change between, having 50 voting shares & 100 voting share, everything else being equal** |  |  |  |  |  | **1.2%** |  |  |  |  |

As seen above, by lowering the number of max voting shares, attacker's voting multiple increases while his additional collateral requirement aslo increases. The increases are roughly the same and cancel each other out, resulting in unsignificat 1% difference when compared with base case. 

#### Exploring different triangle sizes 



| unassigned shares targeted by the attacker | voting shares max | price of kth share | price of one triangle | extra cost of triangles | cost of shares | additional attacker's collateral requirement  |
|--------------------------------------------|-------------------|--------------------|-----------------------|-------------------------|----------------|-----------------------------------------------|
| 10000                                      | 100               | 0.1                | 5                     | 500                     | 1000           | 33.3%                                         |
| 10000                                      | 100               | 0.1                | 6                     | 600                     | 1000           | 37.5%                                         |
| 10000                                      | 100               | 0.1                | 7                     | 700                     | 1000           | 41.2%                                         |
| 10000                                      | 100               | 0.1                | 8                     | 800                     | 1000           | 44.4%                                         |
| 10000                                      | 100               | 0.1                | 9                     | 900                     | 1000           | 47.4%                                         |
| 10000                                      | 100               | 0.1                | 10                    | 1000                    | 1000           | 50.0%                                         |


As seen above, if the price of triangle doubled, additional cost would go to 50%. That is increase of cost by the factor 1.5 (50%)




### Attacker's effective power (gains-costs)



| Exploring attacker's effective share power                                    |             |       |       |             |             |       |             |       |
|-------------------------------------------------------------------------------|-------------|-------|-------|-------------|-------------|-------|-------------|-------|
| num. of honest large stakers (making up the majority of unassigned shares)    | 5           | 5     | 5     | 5           | 5           | 5     | 5           | 5     |
| % of funds of small stakers in the network (with less than Kth shares(100) )  | 10%         | 15%   | 20%   | 25%         | 30%         | 35%   | 40%         | 45%   |
| total shares                                                                  | 10000       | 10000 | 10000 | 10000       | 10000       | 10000 | 10000       | 10000 |
| voting shares                                                                 | 1500        | 2000  | 2500  | 3000        | 3500        | 4000  | 4500        | 5000  |
| attacker's voting multiple                                                    | 6.666666667 | 5     | 4     | 3.333333333 | 2.857142857 | 2.5   | 2.222222222 | 2     |
|                                                                               |             |       |       |             |             |       |             |       |
| **attacker's effective voting multiple**                                          | 5           | 3.75  | 3     | 2.5         | 2.142857143 | 1.875 | 1.666666667 | 1.5   |
|                                                                               |             |       |       |             |             |       |             |       |
| 2x larger triangles attacker's effective voting multiple                      | 3.333333333 | 2.5   | 2     | 1.666666667 | 1.428571429 | 1.25  | 1.111111111 | 1     |



Observe, the last 3 rows, these define attacker's gain under different network topologies, explored in the gains section. 

- attacker's voting multiple
	- his multiply without counting in the additional costs 
- **attacker's effective voting multiple**
	- his multiply accounting for his added costs 
		- costs are calculated based on default values 
- 2x larger triangles attacker's effective voting multiple
	- his multiply accounting for his added costs 
		- costs are calculated based on twice as big triangles 



### Takeaways 

- effectivity
	- In the general case, attacker gains large payoff by hunting for shares
	- In the highly optimistic case, with large triangles(translating into large average share price for small stakers) and with large amount of network TVL(45%) being populated by small stakers this new mechanism can reach the safety of the base case. 
- possible dynamic adjustability 
	- **attacker's effective voting multiple** can be directly gained from network topology, thus it is possible to have the key variables adjust dynamically based on its current state.
	- **operator voting power** can also be dynamically adjusted, It is to be adjusted, the triangles must be adjusted at the same time. 
		- 
	- most realistic adjustment
		- triangle 
			- by prolonging it 
				- effect 
					- triangle size increases (not by much though)
						- adjusting 
							- max voting shares
							- Kth share position 
						- heuristic 
							- if network is more concentrated, it needs larger triangles and vice versa 
							- 
- drawbacks
	- additional network logic + complexity
	- uncertain gains for added complexity
		- works only under very optimistic assumptions about network topology 



--------------------------------

 - motivation for max voting power 
	 - validator centralization between too few operators 
		 - honest players (rational, non-attacking)
			 - 
		 - byzentine players
			 - any preferential treatment for an operator is detrimental to our randomness
				 - 
	 - loss of validator liveness (validator goes offline) 
		 - if operator runs multiple nodes, loss of liveness is not an issue 
	 - 


### Mechanism 3 - max share per Operator condition 

- conditions 
	- validator shares 
		- distributed to at least 4 operators 
		- 



 - base case - no max voting power


- adjusting voting power 
	- compared against base case 
		- no max voting power
	- max limit 
		- if too high 
			- irrelevant
		- if too low 
			- attacker gains 
			- 

















--------------------------------

- Have min amount of voting shares $s_v$ for each round? 
- 