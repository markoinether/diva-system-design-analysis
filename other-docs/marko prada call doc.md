# marko prada call doc


## 2024-01-25 

- what should be the size of the comittee? 
	- 16 
	- 4
- collateral? 
	- does it makes things better or worse? 
- model latency 



to summarize our call


 
contract stuff: 
- work
	- till now done
		- general overview of the overall system and it's properties
			- what is the design space we can explore, what are the critical things to focus on (randomness -> allows to decrease collateral)
		- explored pros & cons of current system design plus possible alterations
	- going forward
		- working on improving design doing modeling, analytical work, modeling, goal is finding the right parameters for the launch (pool size, collateral amount...)
	  - payment:
		- can take tokens instead of USD (to help with cashflow)
		 - rate - the current base rate (10k) is lower than my previous rate at SSV, depending on the DIVA price, the overall will be roughly the same as in my previous engagement, seems reasonable IMO based on the type of work and engagement. 

tech stuff: 
- answer what is the sweet spot in the number of val shares? (4,7,16?)
	- reasons for lower amount of shares
		- bandwidth load 
		- ? how many is too many P2P connections? (problem previously in SSV)
		- larger pools == lower randomness when assigning new operators
			- ? how much lower? 
	- reasons for larger amount of shares
		- allow small operators to participates
			- **main**
				- aim for NOs to be able to participate with 1 or 2 eth
					- -> Eyeballing it, this 7 or 10 shares should be sufficient to reach this threshold 
	- reasons for smaller amount of shares
		- networking 
			- less bandwidth load on nodes 
			- less P2P connections needed
			- -> can we test this in internal devnet? 
		- randomness 
			- ?larger set of combinations of creating a validator?
				- the set $n$ will be same or lower if larger $m$ is chosen
					- -> can be modeled how will the $n$ change 
				- if $n$ is constant $m$ increases randomness 
					- (permutations without repetition) where $n$ is all available operators $m$ is pool/cluster size $\frac{n!}{(n-m)!}$  
			- $n$ has much stronger weight than $m$, the effect can be analyzed
### takeaways

- we want to keep the property of small NOs to participate -> aim for 1/2 eth 
- we want high resiliency of validators within the network -> reached at 7 shares already IMO
- if these two conditions could be achieved at 7, that might be the way to go 
- more shares, give us more room to manoeuvre if for some reason the overall col. requirement would need to be increased
- -> let's test the network load with different num. of shares 


## 2024-01-26

- Agenda

excalidraw ext

- to do 
	- answer 
		- what is the safe amount of collateral per validator? 
			- prerequesite
				- ? how much randomness can we expect 
				- ? how much visibility over the network can we expect? 
				- 


- randomness 
	- prada 
		- there may be situation where we lose the randomness 
		- worst case 
			- no randomness 
		- incentivize randomness 
		- ideas 
			- network would view num. of Operators 
		- honest scenario 
			- each one is honest 
				- marko
					- honest action should be rational 
						- e.g. operators should not receive higher rewards by deploying more operator instances 
	- ? what should be a good num. of tickets one operator should get? 
- find
	- Keyshare prices 
		- how much is the amount you pay for first keyshare? 
		- how much for last? 
		- by how much to decrease it? what is the function of the 
	- what is the max amount of lottery tickets per operator? 


- operator sybil attack -> how easy / hard is it fish for validator shares? 
	- attacker has lower capital efficiency 


### Useful terms

CM - collateral multiplier, base case is that CM == 1, i.e. if 1 validator is split into 16 shares, 1 share will cost 32/16/1 == 2ETH, if CM is 2 than one share would cost 1ETH (32/16/2). The higher the CM the better the capital efficiency and lower the collateral_per_validator

### Takeaways


- concern / thing to solve for 
	- **randomness is king** 
		- we need to design mechanisms coordinate to keep randomness under any network conditions (network is full or empty). This gives us the ability of much higher capital efficiency than rocketpool and other systems. **Under very low randomness capital efficiency is actually worse** than in rocket_pool and similar systems. 
			- -> ways how to ensure randomness 
				- RpC (Rewards per Collateral) mechanism
					- pushes system towards always having unassigned shares $s_u$  (free TVL capacity)
					- has it's issues, see more detailed analysis [[diva-system-design-docs/system-design/Diva rewards allocation analysis#RpC (Rewards per Collateral) pro rata rewards]]
				- ? New prada's mechanism? 
				- ? can we incentivize free TVL capacity under  RpS (Rewards per Share) paradigm?
		- IF LOW -> CM LOW, if we cannot keep randomness, our base case for collateral is that of rocket_pool (4)
		- IF HIGH -> CM HIGH, we want to get here to increase the network capacity & operator profitability 


### Next steps

- marko -> study / model
	- Keyshare prices 
		- how much is the amount you pay for first keyshare? 
		- how much for last? 
		- by how much to decrease it? what is the function of the 
	- what is the max amount of lottery tickets per operator? 
	- 
- prada -> write down new mechanism  
	- operator / operators rewards
		- properties 
			- keeps RpS(rewards per share dynamics)
			- RpS are dynamic and change 
				- what do they depend on? -> what is the reward function? 
		- ? pros / cons? 
			- what are they? 



## 2024-01-31 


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



## 2024-02-01


- slashing 
	- uncorrelated
		- slashing 
			- 1 slashing
			- bleeding 
			- inactivity 
	- correlated slashing
		- slashing 
		- bleeding
- ? what is the correlation risk? 


- Prada
32 ETH are slashed when 33% of the network (300k validators are slashed)
1.05 ETH are slashed when 1 validator is slashed
0.1% of the network




- -> analyze -> if 100 shares is the max voting power, what is the cost of attack? 
- -> DIVA utility, Operator collateral? 
	- e.g. 
		- operator deposits .18 eth if + 1 DIVA OR .2 ETH
			- DIVA -> part of the collateral 
			- lowers col. requirement of ETH 
	- can we find any other way? 
	- gives diva price floor 


- max voting power forces implied cost $c_{o+}$ 


## 2024-02-19


- get stakers in (TVL)



- balancer pool 
	- - incentive -> create a liquid pool for divETH
	- mechanism
		- 80 wdivETH / 20ETH
	- - incentive -> create a liquid pool for DIVA
		- 80 DIVA / 20wdivETH
			- large liquidity 
			- 
			- criticisms 
				- you are not attracting 
		- pool gets incentive 
	- prada concerns 
		- added dependency 

- ve token contract 
	- mechanism -> locking token, can vote 
	- can deposit divETH 
	- can also deposit balance LP 


- motivation 
	- increase TVL divETH
	- lock DIVA + give it value 


- basic mechanism 
	- give extra DIVA to divETH holders to attract liquidy into the system
		- have target for TVL 
	- also to a specific liquidity pool (balancer)
		- have a target for liquidity 
	- give extra DIVA to DIVA holders who lock their tokens into ve token contract 
		- ?Give extra DIVA to DIVA LPs? 


```solidity

function deposit_col()

```

- triangle shape
	- what are the reasons for 
	- rocketpool
		- discourage 90th percentile 
	- lido
		- assume stakers capital == operators cap. 
- analyze K 



Analyze DIVA col. multipler 
- by how to lower DIVA collateral multiplier?  
- diva_col_multiplier(totalSuppy(divETH))
	- check correlation between token mCap of token vs TVL
		- RPL 
		- 


## 2024-03-14

raul 
- speaking with different AVSes 
	- approach 
- eigenlayer pitch 
	- security worth x amount of ETH

avses needs 
- security in terms of ETH value 
- eigenlayer provides API 
