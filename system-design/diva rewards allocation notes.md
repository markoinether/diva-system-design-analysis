# diva rewards allocation notes


- NOs must voluntarily participate in validator ceremonies, there is no way around this.
- Even if Coordinators can force NOs to create a cluster, if creation fail there is no way of provably identify non-participating nodes 

## Solutions 

### boost period mechanism


**Important**
- property we are aiming for
	- It should be always advantageous for NO to deposit new col. and there are no timing games 
	- Dominant strategy should be simple, just deposit collateral with no timing games.  

- what is the best we can do calculating rewards based on $s_p$? 
	- limit by how much does the $o_r$ increase
		- monitor it in time 
	- ? have stable $o_r$ and play with redistribution? 
		- ? can we somehow incentivize new share into the network??? 
			- more stake = more rewards 
				- ? can we incentivize network capacity somehow? 
				- how to break the harmful equilibrium we tend to get to? 
					- we should not change the overall pool just the distribution 
						- ? based on what? 
	- **main principle to break harmful equilibrium**
		- only share allocated during boosted period should receive boosted rewards
			- ? does it break the harmful equilibrium?
				- ? operator still optimizes between between increasing allocation chances & decreasing rewards
				- -> depositing more shares -> lowering profits of already boosted shares but increases his chances of receiving new ones 
		- For this mechanism to be set correctly we need to know what is the "natural" network state without boost to have benchmark to analyze against  

- have a "boost" period
	- this removes the harmful equilibrium at low network capacity 
		- whenever capacity is low, there is a large incentive for any NO to defect and deposit more collateral, since his chances of capturing boosted rewards go up
	- all shares allocated in this period gets higher reward for some time (1 month)
		- this should remove the incentive of keeping higher equilibrium for stable NOs 
	- this boost period should not be binary (if it is binary creates race condition for NOs to deposit at one time, $s_i$ experiences huge swings)
		- Boost should increase in time until max boost e.g. 1.5x is reached
			- at any time operator gets allocated shares, he would be receiving the boost at the allocation time (e.g. 1.2x)
	- **timing games are still present**
		- NO when depositing more shares optimizes between lowering boost and increasing his chances of getting boosted rewards
			- ? how big of a problem is it? 
				- Not much for small operators as they will not affect the boost much 
				- ? how much shares would NO have to deposit to affect the boost? 
					- depends on the network topology, the zero hypothesis is that network will be dominated by few large players
			- solution (not really) 
				- We could discount NOs shares from his boosted rewards clac. 
					- **This is gameable**, incentivizes NOs to join into pools 
	- complexity
		- **network state of $s_i$ (defining boost) needs to be regularly updated at smart contract level
			- **network boost must be smooth** => frequent updates 
			- Who would update it? 
			- ? Is there currently any network view of network capacity? 
				- -> yes, collateral of each NO must be recorded
		- time of share allocation must be rerecorded 
			- ? is this is already done by the coordinator at the time he is depositing new validator? 
			- at share allocation time, extra boost can be calculated by checking the current boost level + num. of shares 
				- it can be treated as added bonus to current reward calculation 


example 
1. network capacity $c$ is below the target of $s_i$ at $T_0$
2. boost starts growing slowly, increasing incentive for NOs to deposit more $s_i$. 
3. operators see this, start gathering more resources, to deposit more $s_i$ into the network
4. at $T_1$ $c$ is still below capacity, boost is at 1.1x any share that get's allocated during this period, gets 1.1x boost 
5. Either: 
	1.  $c$ returns to equilibrium, since NOs are depositing $s_i$ into the system that are getting allocated
	2. In this scenario all of the share allocated in this period get boosted rewards for some period (1 month)
6. OR: 
	1.  $c$ continues to decrease, thus the incentive for NOs to deposit $s_i$ into the system increases until $c$ stabilizes starts going up




	- effects (negative mostly )
		- ? leads to a constant num of $s_i$ in system?
			- this is not a desired property, as system grow, we need to keep growing the capacity to insure randomness of share distribution 
		- no effective self correcting behaviour 
		- leads to various "share hunting" strategies
		- discriminates small stakers 
		- worse pricing of network resources
			- network free capacity does not get priced 



### "bonus rewards", when $s_i$ turns to $s_a$ a bonus reward is paid, simulating $s_p$ payout

example 
- NO gets rewarded for his $s_a$ at regular checkpoints
	- these rewards are determined by $n_f$ multiplier 
- at time of share allocation, he receives a bonus, equal to his oldest $s_i*timeActive$ with $timeActive$ = 1 month (or other) period being the max. He receives rewards as if h $s_i$ was active for one month or less, depending of the time of $s_i$ deposit. 

- up to 4000 keyshares 

- prada strategies 
	- one NO can 


- $s_i$ 
	- staking rew
	- operator rewards
		- once 


- 


- solution 
	- have "bonus rewards", when $s_i$ turns to $s_a$ a bonus reward is paid, simulating $s_p$ payout. The bonus has a ceiling, some max time frame for which payouts are paid (1 month backwards payout max)
		- issues 
			- complexity
				- ? how hard is it to track rewards in this case? 
					- **network state of $s_i$ (defining RpS + $o_r$ ) needs to be regularly updated at smart contract level**
						- track collateral deposit time (done via smart contract, is tracked already any time collateral is deposited)
							- needs to keep track of time of collateral deposit 
						- time of share allocation must be recorded 
								- ? is this is already done by the coordinator at the time he is depositing new validator? 
							- rewards calc: 
								- at the event of share allocation, extra bonus is added
									- based on the $s_i * Time$,  $IF, \ time > maxPeriod$,  $s_i * maxPeriod$ 
								- this reward bonus gets added to the operator balance at the time of share alloc.
								- prerequisites
									- track $o_r$ for each period 
									- track $s_i$ for each period 
									- 
							- -> old calc + reward bonus when share allocated 
								- Note: we need to discourage frequent collateral changes (removal) to prevent "share fishing"
			- ? what is the chance of my shares getting an allocation within a period? 
				- we can analyze this 
			- would FIFO or FILO be better? 
				- FILO is more profitable for operators, would seem like the more natural option 
					- No preferential treatment, all $s_p$ are getting the same higher rewards provided $s_i$ get allocated within a month
						- ? what is the probability of receiving shares within this period? 
							- -> analyze
								- we want to set the period such that it supports $s_i$ in the network 
					- unlike with 2nd mechanism, here NO's dominant strategy is to deposit col. as soon as possible, since he is always receiving strictly more, providing it gets allocated within the period. 
						- **No timing games** -> this is what makes this mechanism strictly superior 


				- share flooding 
					- 1 month limit seems to prevent this 
						- share must be allocated within a month from depositing 
							- desired effects 
								- prevent big players just to flood the system with cheap liquidity 
								- there is no point in depositing shares if they don't get allocated within the period 
									- -> by controlling the period, we are effectively controlling the $s_i$ in the system 

			- differences with CpS analyzed in v3
				- positive effects seem to hold 
				- ? what do we do with extra rewards that get allocated to $s_i$ but are not received within 1 month? 
					- flow them back to $R_o$ pool, redistribute back to NOs 
					- keep as insurance pool 
				- instead of receiving rewards for $s_p$ rewards are received for $s_a$ + 1 month bonus for $s_i$ 
				- ? do we really incentivize $s_i$? 
					- only within limits (can be analyzed + set)
						- only those which are allocated receive rewards
						- if NO deposited $s_i$ don't get allocated, he is diluting his own rewards, thus NO is depositing only if he expects them to get allocated in around the period 
							- NO will be optimizing to deposit only so much $s_i$ that have a reasonable chance of getting allocated shares within period 
							- -> what we are incentivizing in truth is for NOs to deposit $s_i$ 1 month before it is utilized. 
								- by playing with this period we are controlling how long of a buffer the network needs. 

