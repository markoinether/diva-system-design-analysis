# Diva rewards allocation v3

- [[#Definitions|Definitions]]
	- [[#Definitions#Shares|Shares]]
	- [[#Definitions#Rewards|Rewards]]
		- [[#Rewards#Rewards distribution|Rewards distribution]]
	- [[#Definitions#Mechanism needs to be optimising for|Mechanism needs to be optimising for]]
	- [[#Definitions#Distribution Mechanism requirements|Distribution Mechanism requirements]]
	- [[#Definitions#Focus|Focus]]
- [[#Mechanisms|Mechanisms]]
	- [[#Mechanisms#Mechanisms with variable $o_r$|Mechanisms with variable $o_r$]]
		- [[#Mechanisms with variable $o_r$#Example|Example]]
		- [[#Mechanisms with variable $o_r$#Observations|Observations]]
		- [[#Mechanisms with variable $o_r$#Exploring harmful equilibria|Exploring harmful equilibria]]
			- [[#Exploring harmful equilibria#Example|Example]]
				- [[#Example#Mitigating negative effects|Mitigating negative effects]]
	- [[#Mechanisms#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)|Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#RpC (Rewards per Collateral) mechanism|RpC (Rewards per Collateral) mechanism]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#Example|Example]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#Observations|Observations]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#Criticisms|Criticisms]]
			- [[#Criticisms#Large inflow of new operator collateral results in diluting operator profits, while requiring little work|Large inflow of new operator collateral results in diluting operator profits, while requiring little work]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#Positive Effects|Positive Effects]]
			- [[#Positive Effects#Decoupling of share allocation & rewards distribution|Decoupling of share allocation & rewards distribution]]
			- [[#Positive Effects#Does not discriminate small stakers|Does not discriminate small stakers]]
			- [[#Positive Effects#No preferential treatment for incumbents|No preferential treatment for incumbents]]
			- [[#Positive Effects#Better prices network resources|Better prices network resources]]
			- [[#Positive Effects#Simplicity|Simplicity]]
			- [[#Positive Effects#python code (hide)|python code (hide)]]
		- [[#Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)#not used|not used]]

## Definitions


There is a set of $operators$ $O$  consists of all individual operators 
$O = \{ \text{o}_1, \text{o}_2, \ldots, \text{o}_{\mid O\mid} \}$

The same is true for set of stakers $stakers$ $S$: 
$S = \{ \text{stk}_1, \text{stk}_2, \ldots, \text{stk}_{\mid S\mid} \}$

Also we will treat these two roles separately for the sake of simplicity of the analysis, but since every operator is also required to post collateral which is staked, all operators are necessarily stakers. 

 *thus* Every operator is also a staker and the set of Operators is necessarily smaller or equal than the set of stakers, $O \leq S$. 

### Shares 

shares - Validator key shares, representing shards of a validator key
$s_a$ - active shares - shares already active within the network, assigned as a part of a specific validator
$s_i$ - inactive shares - shares that could be potentially allocated based on available collateral   
$s_p$  $=(s_a+s_i)$ - potential shares- all validator shares that the network can support (including active ones) if all collateral within the system were allocated, then $s_p=s_a$, thus can be thought of as network capacity. 


 $n_f = NetworkFullness = s_a/s_p$ -  ratio of active shares vs potential shares describing network fullness or capacity
	- $\lim_{n_f\to 1}$ (network has **low network capacity(randomness)** -> low amount of inactive shares)
	-  $\lim_{n_f\to 0}$  (network has **large network capacity(randomness)** -> large amount of inactive shares)


### Rewards 

All rewards can be described as set $R_{all}$. This set can be split into two subsets of rewards that are split between Operators and stakers respectively $(R_{operator\ set}=R_{os}, R_{staker\ set}=R_{ss})$ $\in$  $R_{sall}$ . 
Also the operator reward set is made up of rewards of all individual operators 
$R_{os} = \{ r_{o_1}, r_{o_2}, \ldots, r_{o_{\mid R_{o}\mid}} \}$

and we define all operator rewards $R_o$ as sum of all these elements like so: 

 $R_o=\sum\limits_{ r_{o_i} \in R_{os}} r_{o_i}$

The same is true for staker rewards: 

$R_{ss} = \{ r_{s_1}, r_{s_2}, \ldots, r_{s_{\mid R_{s}\mid}} \}$

and where we define the sum of all staker rewards $R_s$ such: 

 $R_s=\sum\limits_{r_{s_i} \in R_{ss}} r_{s_i}$

and $R_{all}$ are all rewards in the system, defined as: 
$R_{all} = R_o + R_s$ 

operator rewards ratio is the ratio of all operator rewards divided by all rewards:
$\displaystyle  o_r = \frac{R_{o}}{R_{all}}$


#### Rewards distribution
Rewards are distributed along two axis. 

1. Staker vs Operator rewards distribution  $R_{s}$ vs $R_{o}$


![](https://i.imgur.com/NoQYJ7Q.png)


2. All Operator rewards amongst individual operators 
   $R_{os} = \{ r_{o_1}, r_{o_2}, \ldots, r_{o_{\mid R_{o}\mid}} \}$


![](https://i.imgur.com/JDAkavT.png)





### Mechanism needs to be optimising for 

- Network Always needs to have **free network capacity**
	- reasons
		- to allow new stakers to come into the system and enough capacity to take new stake.
		- to ensure randomness is conserved when distributing validator key shares amongst operators 
- **Fair operator rewards** 
	- reasons
		- If a Staker-non-operator wants stake with DIVA, network needs to have enough operator capacity
		- high operator rewards lower utility of stakers, the major system stakeholders  

### Distribution Mechanism requirements 

- system should be self adjusting meaning and should not require manual adjustments
- system should always have enough network capacity defined as either:
	- minimal value of inactive shares $Min(s_i) \geq k$ 
	  OR 
	- as a max Network fullness ratio $Max(n_f) \leq k$



### Focus 

The incentive of a staker to participate in the system is clear, they want to get yield on their capital and are looking for best risk adjusted return.

In these reward allocation mechanism we are trying to find the best mechanism to distribute operator rewards. In a decentralized, collateral based protocol the main protocol bottleneck is in ensuring enough network capacity. 

## Mechanisms 

There are two classses of self adjusting mechanisms. 

1. Those directly targeting  $o_r=\frac{R_{o}}{R_{all}}$ ratio and adjusting it in real time. System here has one equilibrium, defined by this ratio. 
2. Those **Not** directly targeting   $o_r=\frac{R_{o}}{R_{all}}$. System splits rewards dynamically between all operators in the operator set $O$. System equilibrium translates into stable $n_f$ - $NetworkFullness$ ratio in this class of mechanisms. This is the first order fast adjustment, and $o_r$ ratio can be adjusted on a longer timeframes(months / years), or not adjusted at all. 


### Mechanisms with variable $o_r$ 

**General mechanism**
Operator rewards  are defined by this or similar function. Its shape does not necessarily needs to be a convex curve as defined below by $\displaystyle \frac{1}{x}$, but it must be monotonically decreasing, in order to push system towards an equilibrium state. Also all increases in operators profit $R_o$  are directly taken from those of stakers $R_s$ and are changing the  $o_r$ ratio. 
![| 400](https://i.imgur.com/bULb9BS.png)


$$
f(x) = k*\frac{1}{x} *i_s*s_a
$$


$k$ is a constant targeting network free capacity, $x$ is a the current network capacity, $i_s$ is the base validator reward per share and $s_a$ is the amount of operator's active shares. $i_s$ is defined as the current validator reward $i_v$ divided by $v_s$, the number of shares a validator is made up of. 

$$
i_s = \frac{i_v}{v_s}
$$

$x$ could be defined in two ways: 

$$
x = s_i \lor x =  n_f  
$$



#### Example 
In these examples we will ignore the amount of operator's active shares $s_a$ since it is constant in these examples and has no effect. 

**Operator rewards function**
We will define network capacity by inactive shares $x = s_i$. The target is to have on average 5000 network shares, thus we set $k = 5000$. Lets look at the effects: 

$$
f(x) = 5000*\frac{1}{x}*i_s
$$
**Equilibrium**
The equilibrium is reached when inactive shares $x = 5000$. As we can see below, $k$ and $x$ cancel out and we are left only with $i_s$ base operator rewards. 


$$
f(x) = 5000*\frac{1}{5000}*i_s = i_s
$$

**Equilibrium change** -> **stake+** -> stakers deploy more capital resulting in network having **lower capacity**

Let's set x to half of its equilibrium value $x = 2500$, meaning we are undershooting the network capacity. The result is  $2*i_s$ meaning at this network state operator earn twice the base operator rewards. This should incentivize new capital to enter the system and push $x$ back to it's equilibrium. 


$$
f(x) = 5000*\frac{1}{2500}*i_s = 2*i_s
$$
**Equilibrium change**-> **stake-** -> stakers withdraw capital resulting in network having **higher capacity**

Let's set x to twice its equilibrium value $x = 10000$, meaning we are overshooting the network capacity. The result is  $0.5*i_s$ meaning at this network state operator earn half the base operator rewards. This should incentivize capital to exit the system and push $x$ back to it's equilibrium. 


$$
f(x) = 5000*\frac{1}{10000}*i_s = 0.5*i_s
$$


#### Observations 

**$i_s$ needs to be set correctly** 
We can see that the mechanism is trying to push the system towards some base operator reward $i_s$. Thus the effectivness of the mechanism hinges on correctly guessing what this $i_s$ should be. This could be very hard since the reward operators expect can change in time as new options of using their resources emerge and old ones vanish. Think of the launch of yet another staking protocol with juicy token subsidy that makes operators' mouth water, withdraw their capital and deploy it into this new shiny toy. 

**System can hold harmful equilibrium (explored in depth in the next section)**
Notice that operator rewards increase as there is less network capacity. If operator has already deployed majority of his capital within the system, it is more advantageous for him not to deploy more capital as this lowers his return on the capital already deployed. Under the network state where majority of deployable capital is held by operators already participating in the system the equilibrium is that network will be held at artificially low free capacity, while operators are profiting from the boosted rewards. The only way how to break away from this equilibrium is by new players entering the system who have no or low network participation, thus by pushing the $i_s$ down their losses are minimal or nonexistent. 

This equilibrium works even if we discount operator's own inactive shares from $x$ so that he is not directly decreasing his own profitability by introducing more $s_i$ into the system but only that of others. 
Even if we do this, operators enter classical prisoner's dillema in which cooperation is much more profitable than defection. At least for the big players who are the ones mainly determining this equilibrium in the first place. 

Moreover, this equilibrium does not only make stakers overpay for operators' services, it also breaks the randomness in the system which is one of the main properties we want to uphold based on **share distribution analysis**.

**-> Generalization**
*Any mechanism which allows for operators in the system to directly affect their overall rewards has a tendency to lead to this equilibrium*


**Large variance of stakers' rewards** 
In this class of mechanisms we are increasing operator rewards by decreasing staker rewards. If we assume there might be large variance in the stakers' profit it results in arguably inferior product for the stakers. Stakers are investors whose preference is usually predictable yield. This it makes the overall staking product of the protocol worse. 


#### Exploring harmful equilibria 

##### Example
**Base reward function**

$$
f(x) = k*\frac{1}{x} *i_s*s_a
$$

Let's have 5 large player currently contributing 70% of the network collateral. Let's take operator one $o_1$ who has already allocated 80% of his capital. Let's explore his profit $P_{1}$. 

His profitability at $T_0$ is  $f(x)_{T_0}$ = $P_{1T_0}$ Let's say the network state is at a low capacity where here receives some multiple $\frac{k}{x}$ of rewards. Actions he can do is deposit new capital into the system and increase his $s_a$ or do nothing. Also for now, we can ignore  the base validator reward per share  $i_s$ since it is constant and doesn't not affect the function. Let's focus on how the $o_1$'s reward multiple $m$ changes based on his action defined as $m=\frac{k}{x}*s_a$
Since everything else is constant, the change in his reward equals the change in the multiple:

$$
\Delta P_{1} = \Delta m = \Delta \Big(\frac{k}{x}*s_a\Big)
$$

Now let's explore the change in the profits of $o_1$ as he deposits new shares into the system from $T_0$ to $T_1$ - shares get deposited into the system: 
$$
\Delta P_{1} = P_{1T_1} - P_{1T_0}
$$
it follows that if  $P_{1T_1} > P_{1T_0}$ than $o_1$ profits increased. Let's have $P_{1T_0}$ as a base case and see what happens if $o_1$ deposits collateral in value of $n$ new shares. At the time his shares become active, but are not yet assigned, he is purely worse of: 

$$
\frac{k}{x+n}*s_a
$$
We can observe that that is purely based on the size of $n$ in relation to $x$, the larger the $n$ the more of a difference it makes. If we set $n$ to be large let's say the same as  $x$ than the operator is lowering his profits by half.  

$$
\frac{k}{x+x}*s_a = \frac{k}{2x}*s_a=0.5*\Big(\frac{k}{x}*s_a\Big)
$$
Is this realistic? At low free network capacity it certainly is. Remember $x$ is defined as a free network capacity, or a sum of $s_i$. 


Now let's explore the change in the profits of $o_1$ as he deposits new shares into the system from $T_1$ to $T_2$ - deposited shares get allocated: 
$$
\frac{k}{x}*(s_a+n)
$$
If we assume that $x$ is not changing, and all $o_1$'s shares get allocated, his profit will clearly increase. The magnitude of the increase depends on the size difference between $s_a$ and $n$. With a large operator who already has large amount of allocated shares $s_a$ their ratio of $s_a$ to $n$ could easily be 25 to 1. If so the overall $o_1$'s profit would increase only by 4%. 

$$
\frac{k}{x}*(s_a+0.04s_a) =1.04*\Big(\frac{k}{x}*s_a\Big)
$$
Now let's observe. At time $T_1$ when operator $o_1$ deposits more collateral, he decreases his profits by half. At some future time $T_2$ when his newly deposited collateral gets fully allocated it will result in a 4% increase. 


![|1200](https://i.imgur.com/653FBga.png)

Edit the file at https://excalidraw.com/#room=c8cd92a5d604d5d9996b,rFHOaLbb5UNoZMKmD2BWtg

Does it make sense for operator to allocate shares? 
It does only if it increases $o_1$'s overall profit. These could be defined as an integral of $o_1$ profits integrated over a time period $T_n$. The shorter his timeframe the larger his chance of being less profitable as if not allocated anything. Operators start earning only after some future period $T_n$ at which the losses from the ($T_1, T_2)$ period are equal to the gains from ($T_2, T_n)$. 

$$
f(T_0)*T_n = \int_{T_0}^{T_n} f(x) \,dx
$$
Thus we can calculate this $T_n$ time like so: 

$$
T_n = \frac{\int_{T_0}^{T_n} f(x) \,dx}{f(T_0)}
$$

To summarize, operator is experiencing immediate loss for uncertain gains in the future. 

So far, we have assumed that all of the operator's shares would get allocated in time. Also, that other operators would not react to this behaviour. 
If we think about the game being played here, it turns into a classic prisoner's dilema. Large allocated operator are watching each other and if one starts allocating capital the rest will join. However all of them know that allocating capital decreases profitably instantly & dramatically for everyone so anytime the network is at low capacity the equilibrium is for none of big players to defect. They have much to loose and not much to gain. 


###### Mitigating negative effects 
The equilibrium described above is problematic. 

- Individual operator's $s_i$ would not be counted towards his constant $x$, thus if he is adding additional collateral, his share price is not affected
	- equilibrium of keeping low $s_i$ across the big players still stands (see paragraph above)
	- every operator now has a different multiple to calculate his reward, this is a nightmare from system complexity perspective
	- incentivizes operators to create operator pools!
- rewards mulitiplier could be limited (it would move only +- 30%)
	- This could be done does not solve the issue only sets the limits differently 
	- It also defeats the purpose of adjusting rewards to incentivize free capacity in the first place. 


This effect cannot really be mitigated. 

**Generalization:**
> Under any mechanism, where operators can increase their rewards by cooperating, there is a large incentive to do so.





### Mechanisms with stable $o_r$ (targeting  $n_f=\frac{s_a}{s_p}$ ratio)

**General mechanism class description**
In this class of mechanisms system keeps stable $o_r$ and finds equilibrium by splitting rewards dynamically between all operators in the operator set $O$. System equilibrium translates into stable $n_f$ - $NetworkFullness$ ratio. This is the first order fast adjustment, and allows for not needing to adjust $\displaystyle  o_r = \frac{R_{o}}{R_{all}}$ ratio, or for it to be adjusted on a longer timeframe.  The $o_r$ ratio directly translates into changing $n_f$ ratio. 

**Addressing harmful equilibria from above**
This class of mechanisms isn't prone to the same class of harmful equilibria as explored above. This is because of the constant $o_r$ operators as a group cannot reach higher profits by cooperating. This is so because in these mechanisms any additional collateral being deposited by an operator is only causing rewards redistribution amongst operators and is zero sum with respect to the whole operator rewards set $R_o$.

#### RpC (Rewards per Collateral) mechanism

Operator rewards are defined by this function. It is a ratio of potential shares $s_{p_x}$ which owned by operator $\text{o}_x$ divided by all potential shares in the system $\displaystyle s_{p_{all}}$ times all operator rewards $R_{o}$. 


$$
f(x) = \frac{s_{p_x}}{s_{p_{all}}}*R_{o}
$$
Where  $\displaystyle s_{p_{all}}$ is a simple sum of all potential shares of all operators in the system defined as:

 $${s_{p_{all}}}=\sum\limits_{ s_{p_i} \in O} s_{p_i}$$
and $i_{s_p}$ is base reward per potential share defined as a ratio of all operator rewards divided by all potential shares: 

$$
i_{s_p} = \displaystyle \frac{R_{o}}{s_{p_{all}}}
$$
also the amount of $R_{o}$ could be defined as amount of all active shares $s_{a_{all}}$ divided by number of shares validator is made up of $v_s$ and multiplied by the current validator reward $i_v$. This gives us $R_{all}$ which we than can multiply by operator reward ratio $o_r$ to get all operator rewards. 
$$
R_{o} = \displaystyle \frac{s_{a_{all}}}{v_s}*i_v*o_r
$$

so we can say that

$$
i_{s_p} = \displaystyle \frac{s_{a_{all}}}{s_{p_{all}}}*\frac{i_v}{v_s}*o_r
$$

thus by simple moving the variables in the expression we can also say that operators rewards are determined by his number of potential shares $s_{p_x}$ and are equal to his potential shares multiplied by base reward per potential share: 
$$
f(x) = s_{p_x}*i_{s_p}
$$
combining the two together we get: 
$$
f(x) = s_{p_x}*\frac{s_{a_{all}}}{s_{p_{all}}}*\frac{i_v}{v_s}*o_r = s_{p_x}*n_f*\frac{i_v}{v_s}*o_r 
$$
for better readability: 

$$
f(x) = n_f\Big(s_{p_x}*\frac{i_v}{v_s}*o_r\Big)
$$

**NOTICE:** 
If we assume the number of operator shares $\displaystyle s_{p_x}$ to be constant and we assume that the overall Etherum staking yield does not change, the change in the operator rewards is fully determined only by this $n_f$ ratio. Under these assumptions we can simplify the equation such that operator's profit is equal to $n_f$ times some constant $C$: 

$$
f(x) = n_f\Big(C\Big)
$$


#### Example 


**Operator rewards function**

Let's look at the profit of operator $o_x$. His rewards are determined by his potential shares $s_{p_x}$ let's keep those constant and assign a constant $c$. The second variable is the base rewards which is variable $i_{s_p}$. Let's observe what happens as new stakers enter and exit the system. 

$$
f(x) = s_{p_x}*i_{s_p} => c*i_{s_p}
$$


**Equilibrium**
System is in equilibrium. That means no capital is entering or exiting the system. If that is true it implies that $i_{s_p}$
is stable. Let's have operator profit defined as $k$. 


$$
f(x) =  c*i_{s_p}+ = k
$$
Now let's observe what happens to $k$ as the equilibrium is broken. 

**Equilibrium change** -> **stake+** -> stakers deploy more capital resulting in network having **lower capacity**

Let's examine what happens in this case.  We know that $i_{s_p} = \displaystyle \frac{R_{o}}{s_{p_{all}}}$, thus if new staker comes, the $R_{o}^+$ increases while $s_{p_{all}}$ stays constant. This results from increasing all rewards $R_{all}^+$. Since we are keeping the stable ratio $\displaystyle o_r$ in this class of mechanisms, if rewards increase but the ratio stays, than both operator rewards ${R_{o}}$  and staker rewards $R_{s}$ must increase proportionally. 



$$
i_{s_p} = \displaystyle \frac{R_{o}^+}{s_{p_{all}}} => i_{s_p}^+ 
$$
The increase of $i_{s_p}$ implies increase in operator's rewards 

$$
f(x) =  c*i_{s_p}^+ = k^+
$$
These increased operator rewards should incentivize new operators to enter the system or existing operators to deploy new capital and return it to equilibrium state. 

**NOTICE:** This change is functionally equivalent to operators removing capital, both are lowering the network capacity and are functionally equivalent. In practice, operators would probably remove their ETH from the system (but not necessarily) also to use it somewhere else which would decrease $R_{o}$ as well, however, this change would still necessarily increase $i_{s_p}$ since operator's potential is always strictly larger than his collateral. If this was not the case operator could not operate more than his collateral.  

$$
i_{s_p} = \displaystyle \frac{R_{o}}{s_{p_{all}}^-} => i_{s_p}^+ 
$$




**Equilibrium change**-> **stake-** -> stakers withdraw capital resulting in network having **higher capacity**
Let's examine what happens in this case.  We know that $i_{s_p} = \displaystyle \frac{R_{o}}{s_{p_{all}}}$, thus if capital leaves, the $R_{o}^-$ decreases while $s_{p_{all}}$ stays constant. This results from decreasing all rewards $R_{all}^-$. Since we are keeping the stable ratio $\displaystyle o_r$ in this class of mechanisms, if rewards decrease but the ratio stays, than both operator rewards ${R_{o}}$ and staker rewards $R_{s}$ must decrease proportionally. 




$$
i_{s_p} = \displaystyle \frac{R_{o}^-}{s_{p_{all}}} => i_{s_p}^- 
$$
The decrease of $i_{s_p}$ implies decrease in operator's rewards 

$$
f(x) =  c*i_{s_p}^- = k^-
$$
These decreased operator rewards should incentivize operators not to enter the system or existing operators to exit some capital and return it to equilibrium state. 

**NOTICE:** This change is functionally equivalent to operators adding capital, both are increasing the network capacity and are functionally equivalent. In practice, operators would probably (but not necessarily) add their ETH to the system at this point which would increase $R_{o}$ as well, however, this change would still necessarily decrease $i_{s_p}$ since operator's potential is always strictly larger than his collateral. If this was not the case operator could not operate more than his collateral.  
$$
i_{s_p} = \displaystyle \frac{R_{o}}{s_{p_{all}}^+} => i_{s_p}^- 
$$




#### Observations 

**$\displaystyle n_f=\frac{s_a}{s_p}$ ratio**
Notice that any changes in the system caused by changing the amount of stake in the system, or operators' collateral necessarily changes this ratio. If new stake comes into the system, it results in more active shares and less potential shares. The reverse is true for operators entering the system. 

**Example**
staker deposits 16 eth, this results in activation of 160 shares.  
If at 
$T_0$:
$\displaystyle n_f=\frac{s_a}{s_p} = \frac{8000}{10000}=0.8$
then staker deposits 16 eth, this results in activation of 160 shares
$T_1$:
$\displaystyle n_f=\frac{s_a}{s_p} = \frac{8160}{10000}=0.816$

This result's in all operators' rewards to increase by 2% $\displaystyle\frac{0.816}{0.8}=1.02$

Where is this extra operator reward coming from if we are keeping operator rewards constant? 
- From the new staked funds. Stakers still get same yield but suddenly operators are running more validators, so there is more rewards to go around. We are keeping constant only the operator rewards ratio $o_r$, not the $R_o$.  

**Operator profit is fully determined by the market**
From the operator reward function $f(x)$ and the examples it should be clear that the operator profit is fully determined by the market, given it is high enough so that the equilibrium is reached at lower than full network capacity $n_f=1$. We should aim to reach this equilibrium at $n_f=0.7$ or similar. 
 
**Operator profit is capped**
Even though individual operator's rewards are fully determined by the market, we can easily observe that there is some max operator profit which is reached when network is running at full network capacity $n_f=1$. We need to make sure that operators' profit are sufficient at much lower capacity, i.e. if the network capacity is 80% full.  

**Increasing operator rewards ratio $\displaystyle  o_r$ decreases network fullness $n_f$**
Operator reward function $f(x)$ implies that increase of $o_r$ increases his rewards. However, at the time it happens it incentivizes new operators to enter the system or old ones to deposit more collateral in. When this collateral inevitably comes and equilibrium is restored, we will be left with new lower $n_f$ at the new equilibrium.
Thus these two variables $\displaystyle  o_r$ changes $n_f$ are inversely proportional. 

$o_r \propto \frac{1}{n_f}$
#### Criticisms 

##### Large inflow of new operator collateral results in diluting operator profits, while requiring little work 
An operator can come and deposit large amount of collateral, capturing large profits without much work required. He can guestimate number of shares the network will likely be able to allocate in time $T_n$ and capture disproportionate amount of network profits. 

**How would it look in practice?**
It seems that operator can just come, and earn a lot in a short time, but is it really the case? 
It is important to note that he is not really diluting the profits of stakers, only of all operators which includes himself. Let's look at the numbers, let's say, he deposits 50% of overall potential shares $s_{p_{all}}$, which results in the drop of operator profitability by 33%: 

$\displaystyle n_f=\frac{s_a}{1.5s_p} = \frac{s_a}{1.5s_p}=0.666n_f => 33\%$ 

He gets one third of all the rewards(50/150), but his profitability has decreased by one third as well. Thus he only gets 66% on his deposited collateral compared to what he would get before he came in, thus instead of getting 33% rewards on his collateral he will be getting only 22% since he has diluted his own rewards along those of everyone else.  

**NOTE:** No operator can suddenly enter with large amounts of collateral regardless of rewards distribution due to the "share fishing" attack protection(for more on this see **share distribution analysis**). Thus he will have to wait until his collateral has "warmed up" and been activated. In this time other operators can enter the system as well. 

**But what if the operator suddenly withdraws when he should start operating large amount of shares?** 
This will not be possible since fast collateral deposits & withdrawals need to be prevented in any case. This needs to be done, since under any reward allocation paradigm, we need to ensure that "share fishing" is not possible.

**Even if fast adding / removing of collateral is not possible isn't it still a problem?**
*Rewards stealing angle* 
Only if network prices resources incorrectly and $resources(s_i)$ $\not\sim$ $resources(s_a)$. 
The question is how much more expensive is it to operate 100 vs 101 vs 1000 shares? 
By have a large amount of $s_i$ in the network, he will get assigned shares in new validators almost immediately. 
If we assume that majority of the operator's costs consists of his collateral (95%) and his operational setup costs(all except paying for computation & bandwidth), such as paying for personal & setting up the machines & maintenance (4%) it does not really matter if an operator has large amounts of inactive shares. He has been already forced to undergo 99% of his costs by providing collateral and setting up his machines and the system prices this resource correctly by pricing $s_p$ and not $s_a$. 

If on the other hand the operator's operational costs grow significantly with each new share he operates, the system is pricing this resource incorrectly. In that case, $s_i$ and $s_a$ should be treated separately and $s_i$ given less weight in the rewards calculation than $s_a$. 

> question for prada -> What can we assume are the marginal cost of operating n+1 share? 

NOTE: Rewards stealing is not unique to this paradigm, but happens also under $s_a$ paradigm as well. The main difference is that the timeframe in $s_a$ paradigm is shorter, since besides "warming up" period operator must wait for his shares $s_i$ to get allocated capital.  

**Rewards can be considered being "stolen" only if the operator's resources are priced incorrectly.** 
If operator's costs for $s_i$ are indeed equal to 99% of $s_a$, there is no stealing going on. Operator is simply providing valuable resources to the network and getting paid for it. If indeed operator is getting out of the system more than he is contributing e.g. $s_i=0.7s_a$ he would be stealing resources. We should have a rough idea regarding this, if the difference between $s_i$ and $s_a$ is significant, we can indeed price them differently. The general mechanism would work the same. 

**Takeaway**: 
It is not clear that coming of large collateral means he is "stealing" rewards. We actually want to encourage this behaviour, since the first order effect is that network has more capacity and the second order effect is that $o_r$ can be lowered and stakers could be made more profitable. 



*Network domination attack*
By this behaviour operator could lower the profitability of other operators so much, that their operation becomes unprofitable and they are forced to leave the network. This does not seem likely if we assume that the marginal cost of continuing ongoing operation is small. 
Even if we don't assume this network domination is possible under any rewards allocation mechanism that has variable operator rewards, since if continuing running the operation is unprofitable for rational stakers, the attacker must be doing this at a loss, hence does not care about rewards. 
**Generalization**
*Any mechanism which adjusts operator rewards based on network conditions is vulnerable to this attack.*

> -> If this is an issue we can have minimal operator rewards. 



#### Positive Effects 

##### Decoupling of share allocation & rewards distribution 
All "share hunting" strategies are rendered useless. The whole host of complexity & optimalization where sophisticated large players launch multiple operators and then consolidate them into one are removed. 
Any behaviour such as this is detrimental the the network and overall welfare it generates. Players are forced to either take suboptimal yield or partake in "share hunting" strategy of some kind. Either of these strategies is costly to the players, in terms of opportunity cost and optimalization cost respectively. It is also costly to the network overall. 

**Generalization**
> *Under any reward distribution mechanism, where $s_a$ carries higher reward than $s_i$ it is rational for operators to hunt for shares, given their costs are lower than their increase in profit.* 

Note that requiring larger collateral per share for the first $k$ shares(collateral triangles) does not solve the issue, since this is only locking the collateral, which could be retrieved and allocated into fever operators at some future time.  

##### Does not discriminate small stakers
Share allocation is a lottery mechanism. Operator's $o_x$ chance of getting a share allocation in any given round is $\displaystyle  \displaystyle \frac {s_{i_{x}}} {s_{i_{all}}}$. Thus if we have a lottery with large number of tickets (large $s_{i_{all}}$) and operator is small thus have few of them (small ${s_{i_{x}}}$) his chance of receiving validator share in any given round is close to zero as can be seen from the ratio. We can already see this in Etherum stakers where median profit of small stakers is significantly lower than large ones, due to the lottery in block production & MEV rewards. 
Rewarding operator based on their $s_p$ removes this lottery element completely, making everyone on equal footing and not further discouraging small stakers whose operational costs are higher anyway from participating. 

##### No preferential treatment for incumbents
In this mechanism new operators after all of their shares "warmed up" get exact same rewards as the old ones. This is not the case if we do not price $s_i$. In mechanisms where $s_i$ is not priced, incumbents are heavily favored. This has the effect of discouraging new large operators from participating or forces them to employ some flavour of "hunting shares" strategy.

##### Better prices network resources 
Any system should try to price resources it requires as correctly as possible to achieve better overall welfare. Our is no different. 
The good question to ask is how much cheaper is it for operator to run $s_i$ when compared to $s_a$ ? 
It is definitely more costly, but is the difference significant?  
If we assume that majority of the operator's costs consists of his collateral (95%) and his operational setup costs(all except paying for computation & bandwidth), such as paying for personal & setting up the machines & maintenance (4%).
At the point of having $s_i$ he has been already forced to undergo 99% of his costs by providing collateral and setting up his machines and the system prices this resource better by pricing $s_p$ than $s_a$. 
In fact the correct way would be to price $s_i=$  $\frac{99}{100}s_a$, however if the difference between the costs they infer is not significant it is not worth the added complexity. 
Also note that large operators who theoretically could benefit from this mechanism more since they could deposit large amounts of capital would be probably worse of than small stakers. The reason for this is that if you are running a large staking operation, your marginal costs of operating the next share (computation & bandwidth) would be much smaller as a ratio of overall costs than for a small operator, since most of the operational costs are fixed(personnel, setup). 

If it turns out that real cost ratio is instead of  $s_i=$  $\frac{99}{100}s_a$, closer to  $s_i=$  $\frac{70}{100}s_a$, than it may make sense to price these two resources differently. However it still holds that it is wanted to price $s_i$. 

##### Simplicity
By treating all potential shares in the system as equals, we mitigates large amount of issues mentioned above, without introducing any additional complexity. It actually makes the share calculation formula simpler than rewarding $s_a$ since system does need to keep track of when do shares get activated. 
















--------------------------------




#####  python code (hide)
```python
import matplotlib.pyplot as plt

# Pie chart sizes
sizes = [90, 10]

# Labels for each section
labels = ["Operator Rewards", "Staker Rewards"]

# Color for each section
# colors = ["#ff9999", "#66b3ff"]

# Explode the 1st slice (i.e., 'Subset 1')
explode = (0.1, 0)

plt.pie(
    sizes,
    explode=explode,
    labels=labels,
    autopct="%1.1f%%",
    shadow=False,
    startangle=90,
)

# Draw circle for a more aesthetic pie chart
plt.axis("equal")
plt.tight_layout()
plt.show()

```


#### not used 


$$
f(x) = k*\frac{ r_{o_x}}{\sum\limits_{ r_{o_i} \in R_{o}} r_{o_i}}*i_s*s_a
$$
