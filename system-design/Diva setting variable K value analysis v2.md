# Diva setting variable K value analysis v2

- [Overview](#Overview)
- [Exploring Operator network topology](#Exploring%20Operator%20network%20topology)
	- [Datasets](#Datasets)
	- [Goal](#Goal)
	- [Defining](#Defining)
	- [Calculating CM depreciation](#Calculating%20CM%20depreciation)
- [Exploring effects of different $k$ levels](#Exploring%20effects%20of%20different%20$k$%20levels)
	- [Setting the bounds & expectations](#Setting%20the%20bounds%20&%20expectations)
	- [How costly is it for operators to run additional operator?](#How%20costly%20is%20it%20for%20operators%20to%20run%20additional%20operator?)
		- [Targeting 30% of network collateral -> 168 ETH Operator collateral](#Targeting%2030%25%20of%20network%20collateral%20-%3E%20168%20ETH%20Operator%20collateral)
			- [k = 100 shares](#k%20=%20100%20shares)
			- [k = 300 shares](#k%20=%20300%20shares)
		- [Effects of triangles on capital efficiency (capital multiplier)](#Effects%20of%20triangles%20on%20capital%20efficiency%20(capital%20multiplier))
		- [Cost of larger triangles (larger k value)](#Cost%20of%20larger%20triangles%20(larger%20k%20value))
			- [Comparison with competition](#Comparison%20with%20competition)
- [Summary](#Summary)
	- [Setting $k = 100$](#Setting%20$k%20=%20100$)
	- [Setting $k = 300$](#Setting%20$k%20=%20300$)
		- [Why 300? Could we go higher?](#Why%20300?%20Could%20we%20go%20higher?)
		- [Course of action](#Course%20of%20action)
			- [Is it worth the hassle?](#Is%20it%20worth%20the%20hassle?)


## Overview 
This report is trying to find answer to setting $k$ value at the right level. It is analyzing setting $k$ at different level and what effects it has on the network security, operator performance and competitiveness of the protocol.   


### Definitions 

ORM - operator rewards multiplier, what is the multiple of yield operator is getting on his capital when compared to solo staker. 
## Exploring Operator network topology 

For the data displayed & graphs in this section see `operator-dist-modeling` repo or folder. 

### Datasets 
We have analyzed two datasets. One is distribution of rocketpool node operators and looking at the distribution of the collateral within the system. This makes sense, since it is the biggest & longest operational collateral based LST protocol. 

The second dataset is Lido's staker distribution. Lido is the biggest staking platform by far and its stake distribution is the best we have that represents LST holders. The power law distribution is similar to that of rocket pool, but the power is larger. 

The collateral levels used in the next section this analysis are derived from the rocket pool dataset, if not stated otherwise.



### Goal

The larger we set $k$ the more costly we are making it for NOs to spin up multiple operators. Our goal is to discourage as many operators from this behavior, to be more exact as much cumulative operator collateral as possible. 

If we want to set the $k$ value such that it discourages some amount of cumulative operator collateral (e.g. 30% of the network) from this behaviour how big would we need to set it? 

Let's look at the data and target 30%. 


![rocketpool data](https://i.imgur.com/VvwZWoq.png)
source: https://github.com/markoinether/operator-dist-modeling/

What is the max amount of operator collateral of the first n operators that make up 30% of the collateral in the network? 
This would be at 92nd percentile of operators, where cumulative sum of collateral is 32% as seen in the graph above. The max collateral at this percentile is 168 eth. 

> Thus we need to discourage all NOs that hold **168 eth** or less from deploying multiple operators. 
****
But what does it mean discourage? What relative drop in performance (defined by capital multiplier CM) is "discouraging enough"?  
### Defining

Let's say that if NOs relative performance drops by one third (33%) it is discouraging enough for the NOs. In reality there is no distinct value, but it is reasonable to expect that larger the discouraging incentive the lower number of NOs will partake in this behavior. 

### Calculating ORM(operator rewards multiplier) depreciation 

Here we will analyze how much worse is the operators ORM, thus performance when running multiple operators. setting $k$ enforces constant cost on the operator, thus we can see that in the limit $k => inf$ the constant extra cost is not much of a deterrent. 
For the data displayed above + code check `operator-dist-modeling` repo or folder. 

Thus for whale operators the size of $k$ is more of a nuisance. The best thing we can do here, is to ask them to publicly pledge to running just one operator. For large public players this could be enough of a discouragement. 



## Exploring effects of different $k$ levels 

To see all the tables and calculations see the sheet named `keyshare K value analysis` in `diva_analysis.xlsx` document.
### Setting the bounds & expectations 

Let's set $k = 0$  or $k = \infty$ 

What we are interested to look at is the change in operator rewards multiplier (ORM). It implies how much higher is his yield compared with just native staking. 

At $(k = 0) => (ORM = 2.90)$. This is the best possible ORM that operator can get. This level is reached when operator pays the lowest possible price per share operated (0.1). 

At $(k = \infty) => (ORM = 1.90)$. This is the worst possible ORM that operator can get. This level is reached when operator pays the highest possible price per share operated (0.2). 


The increase in ORM between low and high $k$ and the max delta is $\Delta ORM \approx 50\%$. Thus by setting $k$ we are determining how quickly will operator be approaching this max profitability by increasing his collateral level. 


### How costly is it for operators to run additional operator? 

The collateral levels used in this section are derived from the rocket pool dataset, if not stated otherwise.

#### Targeting 30% of network collateral -> 168 ETH Operator collateral

##### k = 100 shares

| price of triangle (c_o+)                               | 5              |                   |                    |                              |
|--------------------------------------------------------|----------------|-------------------|--------------------|------------------------------|
| operators capital 30% (15% lido) of network collateral | triangles used | operating capital | capital multiplier | capital efficiency decrease  |
| 168                                                    | 1              | 3260              | 19.40              | 0.0%                         |
| 168                                                    | 2              | 3160              | 18.81              | 3.1%                         |
| 168                                                    | 3              | 3060              | 18.21              | 6.1%                         |
| 168                                                    | 4              | 2960              | 17.62              | 9.2%                         |
| 168                                                    | 5              | 2860              | 17.02              | 12.3%                        |
| 168                                                    | 6              | 2760              | 16.43              | 15.3%                        |
| 168                                                    | 7              | 2660              | 15.83              | 18.4%                        |
| 168                                                    | 8              | 2560              | 15.24              | 21.5%                        |
| 168                                                    | 9              | 2460              | 14.64              | 24.5%                        |
| 168                                                    | 10             | 2360              | 14.05              | 27.6%                        |


Here we can see that every additional triangle (shorthand for extra NO cost, see keyshare analysis) is 3.1%. 
for example running 3 additional operator instances lowers operator's capital efficiency by 9%, effectively lowering his profit at max capacity by the same amount.

> **Takeaway**
To reach the targeted CED (capital efficiency decrease) of 30% operator would have to run **10 additional instances**.


##### k = 300 shares

| price of triangle (c_o+)                               | 15             |                   |                    |                              |
|--------------------------------------------------------|----------------|-------------------|--------------------|------------------------------|
| operators capital 30% (15% lido) of network collateral | triangles used | operating capital | capital multiplier | capital efficiency decrease  |
| 168                                                    | 1              | 3060              | 18.21              | 0.0%                         |
| 168                                                    | 2              | 2760              | 16.43              | 9.8%                         |
| 168                                                    | 3              | 2460              | 14.64              | 19.6%                        |
| 168                                                    | 4              | 2160              | 12.86              | 29.4%                        |
| 168                                                    | 5              | 1860              | 11.07              | 39.2%                        |
| 168                                                    | 6              | 1560              | 9.29               | 49.0%                        |
| 168                                                    | 7              | 1260              | 7.50               | 58.8%                        |
| 168                                                    | 8              | 960               | 5.71               | 68.6%                        |
| 168                                                    | 9              | 660               | 3.93               | 78.4%                        |
| 168                                                    | 10             | 360               | 2.14               | 88.2%                        |


Here we can see that every additional triangle (shorthand for extra NO cost, see keyshare analysis) is 9.8%. We can also see the trend & the linear decrease in capital efficiency, where with every 5eth increase of triangle cost, it imposes additional 3.1% decrease of efficiency, thus yield. 


> **Takeaway**
To reach the targeted CED (capital efficiency decrease) of 30% operator would have to run **3 additional instances**.



#### Effects of triangles on capital efficiency (capital multiplier)

We can require larger triangles from operators, these of course lower the capital efficiency for small operators. These are the different levels of ORM at different levels of collateral with $k = 100$. 

| base ORM | 1.90 |
| ---- | ---- |
|  |  |

| operators capital (ETH) | triangles used | operating capital | capital multiplier | operator rewards multiplier |             |
|-------------------------|----------------|-------------------|--------------------|-----------------------------|-------------|
| 15                      | 1              | 200               | 13.33              | 2.23                        | 1           |
| 20                      | 1              | 300               | 15.00              | 2.40                        | 1.074626866 |
| 30                      | 1              | 500               | 16.67              | 2.57                        | 1.149253731 |
| 40                      | 1              | 700               | 17.50              | 2.65                        | 1.186567164 |
| 50                      | 1              | 900               | 18.00              | 2.70                        | 1.208955224 |
| 60                      | 1              | 1100              | 18.33              | 2.73                        | 1.223880597 |
| 70                      | 1              | 1300              | 18.57              | 2.76                        | 1.234541578 |
| 80                      | 1              | 1500              | 18.75              | 2.78                        | 1.242537313 |
| 90                      | 1              | 1700              | 18.89              | 2.79                        | 1.248756219 |
| 100                     | 1              | 1900              | 19.00              | 2.80                        | 1.253731343 |
| 10000                   | 1              | 199900            | 19.99              | 2.90                        | 1.298059701 |



Here we can observe how does the capital multiplier increases with increasing the operator collateral. Very rapidly at the lower levels, e.g. the difference in CM thus yield between operator depositing 10 and 20 eth is 50%. 

Also as operator deposits more, his capital efficiency increases rapidly. At 100 ETH collateral level it is almost twice that of 10 ETH.

As making the k value larger discourages operators from running multiple instances, it makes small operators less profitable by the same margin.  




#### Cost of larger triangles (larger k value)

The effect of larger triangles is felt mostly by small operators. 
How small is reasonable to analyze? 

![](https://i.imgur.com/j0asyRM.png)

We have picked the value of 32, since in our analysis of operator collateral distribution of the market leader, it is where a significant portion of small operators are concentrated. It also represent substantial number of operators, 58% and it is a natural Schelling point, since it is a cost of one validator. 


| operators capital 10% (7% lido) of network collateral | triangles used | operating capital | capital multiplier | operator rewards multiplier | capital efficiency decrease  |
|-------------------------------------------------------|----------------|-------------------|--------------------|-----------------------------|------------------------------|
| 32                                                    | 1              | 540               | 16.88              | 2.59                        | 0.0%                         |
| 32                                                    | 2              | 440               | 13.75              | 2.28                        | 12.1%                        |
| 32                                                    | 3              | 340               | 10.63              | 1.96                        | 24.2%                        |



At this collateral level, the decreases in capital efficiency are significant. They decrease lineally by 12.1% per increase in triangle sizes by +5 eth, or k value +100 shares. 
With increasing the k value to 300 from the default 100, the ORM decreases by one quarter. 

Although to keep things in context, the ORM is still at a respectable level of 1.96, implying operator performance to be double of vanilla staking.  


##### Comparison with competition 

Here we can see the comparison with competition. Also at this much higher cost of triangles we still are offering 44% higher profits than rocket pool 8 eth mini pools. 
When we compare it with the Lido 2eth minipools, and our $k = 100$ the performance is 10% and 27% lower respectively. 

| comparison with competition      | operator collateral | collateral per validator  | operating capital | operator's fee | operator rewards multiplier | diva base rate vs others |
|----------------------------------|---------------------|---------------------------|-------------------|----------------|-----------------------------|-------------------------------|
| diva 5 eth triangles             | 32                  | 1.9                       | 540               | 0.1            | 2.59                        | -27%                          |
| diva 10 eth triangles            | 32                  | 2.3                       | 440               | 0.1            | 2.28                        | -16%                          |
| diva 15 eth triangles            | 32                  | 3.0                       | 340               | 0.1            | 1.96                        | -3%                           |
| diva base rate (share = 0.2)     | 32                  | 3.2                       | 320               | 0.1            | 1.90                        | 0%                            |
| rocketpool 8eth minipool         | 32                  | 10.4                      | 98                | 0.14           | 1.29                        | 47%                           |
| stader                           | 32                  | 4.4                       | 233               | 0.06           | 1.38                        | 38%                           |
| future - lido                    | 32                  | 2.0                       | 512               | 0.075          | 2.10                        | -10%                          |
| future - roct. 4eth, no RPL bond | 32                  | 4.0                       | 256               | 0.14           | 1.98                        | -4%                           |

## Summary 

To summarize the findings, there are two reasonable paths we can pursue. We can focus more on appealing to small operators and set the $k = 100$ or we focus more on discouraging running multiple operator instances and set $k = 300$ . 

### Setting $k = 100$
The advantages of setting $k = 100$ are clear. Much greater ORM (operator rewards multiplier) for small stakers as can be seen from the table above. We have analyzed ORM at 32eth collateral, however, at smaller levels, the delta between different triangle sizes will be much larger still. This is also where the majority of operators and stakers fall under. 
In rocketpool operator dataset 50% of all operators have less than 16 eth collateral. In lido staker dataset 50% of all staking addresses hold less than 4.56 eth. 
Thus if we want to appeal to these user groups, to pick the lower triangle level would be warranted.

The negative effect is lower cost of running additional operator. The cost imposed on medium size operators (168ETH collateral) is 2.1% in this case compared to 6.6%  at $k = 300$. 

The main rebuttal of this negative effect is that even if we set $k$  to the alternative level of $300$, it does not create significant deterrence for majority of TVL in the network. Even if we take deterrence at 168ETH, which represents only 30% of network's operator collateral the deterrence is still quite small. 
Even if we were to choose the higher $k$ and consider 6.6% performance decrease to be significant, the deterrence works only for minority of the network collateral. If we were to deter 50% of network collateral and still target 6.6% decrease at this collateral level of 685 ETH, it would translate to triangles of size 61.5 ETH or $k = 1230$, more than a 4x increase compared with alternative we are considering at $k = 300$.

Thus by setting large $k$, we could be getting the worst of both worlds. Neither have a strong deterrence for byzantine operators, nor be a significantly better option for the small operators compared with competition.  



### Setting $k = 300$

#### Why 300? Could we go higher? 
We could, as we see from the table above, the ORM at this level is still much better than currently deployed solution. However, if we look into the near future, both main competitors (rocket pool, lido) will comparable or better ORM than us for the small operator cohort. If we want to be a viable solution for small stakers this seems like a reasonable maximum $k$ to set. 
It is important to note, that the implied ORM for 32eth deposit at this $k$ is already very close to the base ORM. Since we get this base ORM when $k$ is set to be infinitely large, it does not matter for this cohort of stakers if $k = 300$ or $1000$ in both cases they are getting the base ORM. 
However, it matters a lot for a medium sized stakers.

If we set $k = 1000$ can we claim that we are a good option for small stakers? 
Theoretically we could. Our base ORM is still high, much higher than competition currently offers. In the near future their ORM should increase to comparable levels. However, when competition gets to this level we will no longer be able to appeal to rational operators to switch to our solution, if they haven't done so already by this point. 

In practice to have a large $k$ can have bad optics on the protocol, since it can be said it heavily favors large and very large operators over smaller ones. While this trade off is completely understandable from security perspective, it may go down badly with our and the wider ETH community. 

#### Course of action 
We could decide that 300 is the way to go. Even our current base ORM rate is almost 50% higher than that of the market leader. 
When rocketpool switches to 4eth no RPL minipool, the operator rewards will be roughly comparable. At this point we could again lower $k$ by one hundred. We could do this twice until we get to $k = 100$. 
We can do this, since protocol's security does not depend on this. Even if we lower $k$ after half a year of operation, it could potentially be beneficial, since it gives us a greater deterrence for operators at the network launch helping us to establish the initial network topology is set. Then again, we are talking mainly about a deterrence for small operators which will most probably not constitute significant part of the network collateral. 

##### Is it worth the hassle? 
Lowering the $k$ network wide could be logistically costly to pull off. It is probably not feasible to recalculate and change `operatorMaxShares()` by the DAO for each operator. Operators would need to trigger `operatorMaxShares()` recalculation would on their own to reflect the new $k$. 


