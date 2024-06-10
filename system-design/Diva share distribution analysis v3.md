# Diva share distribution analysis v3

- [Overview](#Overview)
	- [DVT 101](#DVT%20101)
	- [Definitions](#Definitions)
- [Motivation](#Motivation)
- [Goal - Maximal randomness in share distribution](#Goal%20-%20Maximal%20randomness%20in%20share%20distribution)
- [Cost of corruption (CoC)](#Cost%20of%20corruption%20(CoC))
- [Analyzing CoC Cost of corruption](#Analyzing%20CoC%20Cost%20of%20corruption)
	- [Validator Cluster Control Probability analysis, $P(clusterControl)$](#Validator%20Cluster%20Control%20Probability%20analysis,%20$P(clusterControl)$)
			- [Defining the simulation](#Defining%20the%20simulation)
		- [Results overview](#Results%20overview)
			- [Share control vs Validator cluster control](#Share%20control%20vs%20Validator%20cluster%20control)
				- [Collateral multiplier](#Collateral%20multiplier)
				- [Takeaway](#Takeaway)
				- [Share visibility](#Share%20visibility)
				- [Takeaway](#Takeaway)
		- [Results implications](#Results%20implications)
- [Attacks - Breaking randomness](#Attacks%20-%20Breaking%20randomness)
	- [Targeting validator assignment rounds](#Targeting%20validator%20assignment%20rounds)
		- [Share flooding / fishing attack](#Share%20flooding%20/%20fishing%20attack)
			- [Lowering the cost of attack](#Lowering%20the%20cost%20of%20attack)
- [Takeaways](#Takeaways)


## Overview 
This goal of this analysis is to analyze the distribution of validator share in the system. Why it is important to strive for max randomness, what are the important metrics to optimize for and what are the possible attack vectors and their mitigation.

### DVT 101
Our system is built leveraging Distributed Validator Technology(DVT). DVT splits each validator key into multiple shards / key shares or simply just shares. All of these will be used interchangeably in this doc.

Assigning key shares to operators instead of full validator keys has multiple downstream effects. For the purposes of this analysis, the crucial one is that validator is (hopefully) distributed among multiple operators. Thus no operator has full control over the validator and cannot steal MEV or cause slashing unless he owns enough validator shares(11) to reconstruct the full validator key. 

### Definitions


$shares$ - Validator key shares, representing shards of a validator key.
$s_a$ - active shares - shares already active within the network, assigned as a part of a specific validator
$s_i$ - inactive shares - shares that could be potentially allocated based on available collateral   
$s_p$  $=(s_a+s_i)$ - potential shares- all validator shares that the network can support (including active ones) if all collateral within the system were allocated, then $s_p=s_a$, thus can be thought of as network capacity. 


$cluster$ - Validator cluster, a cluster of shares that define a specific validator. In this analysis the cluster value used is **16**, a number used in current testnet.

$treshold$ - cluster treshold, an amount of shares necessary for reconstructing the full validator key. In this analysis the thershold value used is **11**, a number used in current testnet.

 $n_f = NetworkFullness = s_a/s_p$ -  ratio of active shares vs potential shares describing network fullness or capacity
	- $\lim_{n_f\to 1}$ (network has **low network capacity(randomness)** -> low amount of inactive shares)
	-  $\lim_{n_f\to 0}$  (network has **large network capacity(randomness)** -> large amount of inactive shares)


## Motivation 

Our motivation is to have share distribution which results in the best possible **system robustness & capital efficiency**. 

## Goal - Maximal randomness in share distribution 
By maximizing randomness in share distribution in our system, we maximize the cost of the attacker. The max cost we can have him bare is equal to his uCoS (unassigned Collateral at Stake) under the conditions of perfect randomness in the share distribution. 

**NOTE:** All share allocation mechanisms which treat operator as a separate entity and give preferential treatment to smaller operators are strictly worse from the randomness perspective. This is so, because attacker can always run multiple operators. 

**General rule**: 
All share allocation mechanisms which gives any preferential weight to having same number of shares distributed amongst two or more operators has worse randomness properties. There exists at least some situations under which it is more advantageous for the attacker to control multiple operators. While Attacker's costs are known his expected profit from spinning up another operator is unknown.  

## Cost of corruption (CoC)
How much does it cost on average to gain control over a validator in the system? 

The prerequisite of an attack on a staking protocol is for the attacker to take control over validators in the system. Two main attack vectors were identified (Voluntary slashing + MEV stealing), both of which depend on attacker having control over a validator. More on this in [[Diva system critical issues analysis]].


The best that we can do is to maximize the cost of corruption. This would also inform us regarding what should be the required CpS(Collateral per Share) and quantify how costly thus likely the network attacks are under various collateral sizes. 

**Helpful heuristic:**

$Cost(ClusterControl) \approx maxPossibleHarm$ 

To try to achieve this level of security makes intuitive sense as the cost of attack for the attacker would be larger or at least equal to the harm to the network. There are important caveats to this as a rational attack would profit by shorting the protocol token, so the main shorting attack could still be profitable even if attacker's cost is high.  



## Analyzing CoC Cost of corruption


**What is the cost for an attacker to gain control over a validator?** 

This is the question we have tried to answer in this analysis. We are interested in the expected cost which is probabilistic based on probability of receiving control over the validator cluster multiplied by validator control cost.

$Cost(ClusterControl) = \frac{Cost(ValidatorThreshold)}{P(clusterControl)}$

Since $Cost(ValidatorThreshold)$ is trivial to calculate and is simply the cost of share multiplied by number of validator threshold, we seek to understand the probability $P(clusterControl)$. 


### Validator Cluster Control Probability analysis, $P(clusterControl)$ 

**What is the probability of controlling a cluster at different levels of inactive shares control $s_i$?**


##### Defining the simulation
We have created a model that simulates share assignment. We assume honest majority and an attacker. We check the probability of attacker controlling a validator under different levels of network control, defined as a ratio of attacker controlled  inactive shares $s_i$ from the pool of all inactive shares. We start at 1% of network control and test for each additional percentage point up to 100%. 

For each instance the model generates all inactive shares for a given round, samples certain number of shares (defined by the attacker controlled ratio) of attacker controlled shares at random and checks how many validators will the attacker control.

Share distribution has been simulated to be allocated both all in one round and also in multiple rounds, both yield the same probability of validator threshold assignment. To see the code check `cluster_modeling_one_round.py` and `cluster_modeling_many_rounds.py`. 
If you want to graph the results run `cluster_modeling_one_round_graph.py`, make sure to set the variable `TVL_in_eth` to some reasonable value e.g. `1500`. The higher the value, the longer will the simulation take and the smoother graph it will generate. 


From each simulation we get the distribution of what is the implied $attackerClusterRatio$ for a given $attackerShareControlRatio$. We get an explicit number of controlled clusters, which at a large enough sample closely approximates the probability of this distribution. 

$attackerShareControlRatio = \displaystyle \frac{s_{i_{attacker}}}{s_{i_{all}}} => attackerClusterRatio = \displaystyle \frac{clusters_{attacker}}{clusters_{all}}$


Down below we plot $attackerClusterRatio$(orange line) for various levels of $attackerShareControlRatio$ and compare it with the base case of assigning full validators (blue line - no DVT).



#### Results overview
![each simulation runs on distributing 150000 ETH, sampling for 11/16 cluster control set](https://i.imgur.com/yDhmlzo.png)
source: https://github.com/markoinether/cluster-modelling

##### Share control vs Validator cluster control
- **40% share control - Target** 
	- ~2% cluster control, negligible 
- 45% share control - Still good
	- ~5.6% cluster control 
- 50% share control - Still good
	- ~10% cluster control 
- 60% share control
	- ~30% cluster control
- 70% share control
	- ~66% cluster control, break even 
		- **from this point DVT is detrimental**  (orange crosses blue line)
- 80% share control
	- 90% cluster control
- 88% share control - **full network control**
	- 99% cluster control


**DVT breaking point**
The ratio of the controlled shares at which controlling shares gives attacker a higher chance of receiving a control over a validator than is the ratio of share he controls. We call it the breaking point, because after attacker reaches this ratio, the DVT mechanism makes validator control less costly for the attacker compared with not using DVT. 
With using $11/16$ threshold this point is at ~ 66% of share control in a given round. 


###### Collateral multiplier

Collateral multiplier is defined as ratio of share control divided by ratio of cluster control. 


$CM = CollateralMultiplier= \displaystyle \frac{attackerShareControlRatio}{attackerClusterRatio}$


If we assume that attacker controls no more than 40% $s_i$ in any given round and the share distribution is random, the worst $CM$ is $20$. This variable is useful, since it tells us that in the validator distribution rounds where the attacker has no more than 40% of shares, his cost of receiving a full validator are roughly $20x$ larger than is the $Cost(ValidatorThreshold)$. 

That is the case because it implies the probability $P(clusterControl) = 2/40 = 1/20$ which is inversely translated into the $Cost(ClusterControl)$.

$Cost(ClusterControl) = \frac{Cost(ValidatorThreshold)}{P(clusterControl)}$

$Cost(ClusterControl) = \frac{Cost(ValidatorThreshold)}{1/20}$

**Examples**

**<40% share control** 
- cost of corruption is up to 20x collateral (40/2)
	- -> NO can operate up to 20x his collateral
		- -> $CollateralMultiplier = 20$


**<45% share control** 
- cost of corruption is up to 8x collateral (45/5.6)
	- -> NO can operate up to 8x his collateral
 		- -> $CollateralMultiplier = 8$ 
 
**<50% share control** 
- cost of corruption is up to 5x collateral (50/10)
	- -> NO can operate up to 5x his collateral
		- -> $CollateralMultiplier = 5$ 

###### Takeaway
> We need to make it very costly for the attacker have a large share control ratio ($attackerShareControlRatio$) in any given round.

###### Share visibility

The caveat with this model is also that not all attacker-controlled shares may be observably attacking the network. Ideal obfuscation mechanism attacker can employ is to own shares by as many operators as possible which should be discouraged. In the extreme every share could be run by a separate attacker-controlled operator. 

The **CoC hinges on the attackers ability of hiding the ownership** of non-attacking shares (those that are a part of other clusters) or the lack there of. 

$CoC =attackerSharesValue * shareVisibility * CollateralMultiplier$

CoC under <40% share control with 50% share visibility 

$CoC =attackerSharesValue * 0.5 * 20 = attackerSharesValue * 10$ 
	- These results are still good, but this is under perfect randomness, the question will be how close could we get to it. 

###### Takeaway
> We need to make it very costly for the attacker to run many operator instances

#### Results implications

The simulation implies few things:
- We need to have as close to random distribution of validator share as possible in **each round**
	- each round is important here 




## Attacks - Breaking randomness 

In general we assume that attacker does not want to have large stake in the system. He is trying to maximize the impact he has with as little resources as possible. 

It is plausible that a large network stakeholder would be an attacker, although it is highly unlikely. Most attacks we have seen are attacks with limited resources (defi hacks) or extremely large potential payoff (UST depeg). 

> system should be robust in the sense that any advange is costly, to be more exact at least as costly for the attacker as for the honest player

### Targeting validator assignment rounds 

#### Share flooding / fishing attack

Attacker floods the network with large amount of inactive shares. We can gage the cost of this attack. Since attacker needs to have at least 66% of $s_i$ ideally 80% we can see that attacker needs to match the $s_i$ of honest validators to gain the required saturation in each round. 

**Cost of attack**
Let's say attacker needs 80% of shares, thus he needs 4x the number of honest shares $s_{i_{honest}}$ in the system. 
$\displaystyle s_{i_{attacker}} = s_{i_{honest}} * \frac{80}{20}$

> Thus to maximize the attacker's cost of attack we must maximize the honest shares $s_{i_{honest}}$ in the system. 

##### Lowering the cost of attack

**Timing attack - flooding at times of low $s_{i_{all}}$**
It is important to note that attacker can be strategic in terms of when he decides to flood the network with his shares.

One strategy is for the attacker to wait for low amount of $s_{i_{all}}$ and deposit shares at this time. 
*Attack prevention -> "warming up" period:*
> Solution: Do not allow for instant activation of collateral. 

To mitigate this attack to a major extent we can establish a "warming up" period. This is a period during which operator's shares would get slowly introduced into the set of all inactive shares $s_{i_{all}}$. There would need to be some randomness employed in the allocation time. 


**Share recycling attack - recycling non-controlling shares**
Another strategy is for the attacker to withdraw shares that are assigned to validators which attacker does not control. From the perspective of the attacker the share which do not lead to validator control are useless. Since even at lower share saturation attacker has still a chance of receiving all validator shares, he can simply play this lottery every round. He will win only few rounds, however, if he can withdraw his collateral from the non-controlling shares, he can slowly recycle his shares only into the validators he controls.

*Attack prevention -> "cooling down" period:*
> Solution: Do not allow for quick removing of collateral. Shares need to be removed at random.  

To mitigate this attack to a major extent we can establish a "cooling down" period. This is a period during which operator's shares would get slowly removed from the set of all inactive shares $s_{i_{all}}$. There would need to be some randomness employed in the removal time. Also operator cannot choose which shares to remove, only how many. 




## Takeaways
These are the major takeaways from this analysis

- All share allocation mechanisms which give preferential treatment to smaller operators are strictly worse from the randomness perspective. This is so, because attacker can always run multiple operators.
- We need to make it very costly for the attacker have a large share control ratio ($attackerShareControlRatio$) in any given round.
	- Do not allow for instant activation of collateral
	- Do not allow for quick removing of collateral. Shares need to be removed at random
	- Have a large TVL at genesis of multiple non-colluding parties 
- We need to make it very costly for the attacker to run many operator instances
