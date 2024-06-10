# Diva restaking protocol system overview

- [System Overview](#System%20Overview)
	- [Description](#Description)
	- [Actors](#Actors)
- [Our competitive advantage](#Our%20competitive%20advantage)
	- [Solving the collateral problem](#Solving%20the%20collateral%20problem)
	- [Standardizing Staker<>Restaking module<>Operator relationship](#Standardizing%20Staker%3C%3ERestaking%20module%3C%3EOperator%20relationship)
	- [Mechanisms for Staker<>Operator matching](#Mechanisms%20for%20Staker%3C%3EOperator%20matching)
			- [Mechanisms charts](#Mechanisms%20charts)
		- [Market matching](#Market%20matching)
			- [Automatic matching](#Automatic%20matching)
				- [Staker's choice](#Staker's%20choice)
		- [Independent Restaking modules](#Independent%20Restaking%20modules)
		- [Operator choice mechanism](#Operator%20choice%20mechanism)
			- [Actors' actions](#Actors'%20actions)
				- [AVS's actions](#AVS's%20actions)
				- [Operators' actions](#Operators'%20actions)
				- [RSM's actions](#RSM's%20actions)
				- [effects](#effects)
			- [AVS job lifecycle](#AVS%20job%20lifecycle)
			- [Benefits](#Benefits)
- [User flows](#User%20flows)
	- [AVSes](#AVSes)
	- [Operators](#Operators)
	- [Stakers](#Stakers)
		- [Actions](#Actions)
	- [Restaking modues](#Restaking%20modues)
- [Operational requirements](#Operational%20requirements)
	- [System requirements](#System%20requirements)
		- [Payment logic](#Payment%20logic)
		- [Performance tracking](#Performance%20tracking)
	- [Operator's Operational requirements](#Operator's%20Operational%20requirements)
- [System Modules](#System%20Modules)
	- [AVS module](#AVS%20module)
	- [Staker<>Operator module](#Staker%3C%3EOperator%20module)
- [Tokenomics](#Tokenomics)
	- [Token Uses](#Token%20Uses)
- [Governance](#Governance)
	- [Principles "minimal viable governance"](#Principles%20%22minimal%20viable%20governance%22)
	- [What are the questions / process needed to be decided by the protocol?](#What%20are%20the%20questions%20/%20process%20needed%20to%20be%20decided%20by%20the%20protocol?)
		- [Necessary](#Necessary)
		- [Optional](#Optional)
		- [What should be the decisions being voted on?](#What%20should%20be%20the%20decisions%20being%20voted%20on?)


## System Overview 

### Description
The restaking module is based on native Diva staking solution. Thus every operator must run Diva node, plus optionally AVS modules he wishes. 
When Operator does not have enough own collateral, he signals what AVS modules he is willing to run, what is his take rate(ratio determining how much reward will he pass to Restaking module). 
Restaking modules are receiving funds from stakers and delegating it based on their Risk / Reward preference to various operators. 



### Actors 

**AVSes** - Consume Operational services & collateral
**Operators** - Provide Operational services
**Stakers** - Provide collateral

## Our competitive advantage

### Solving the collateral problem 
Our big advantage is that we have large amount of small & medium independent operators within the system who are not constrained by the requirement to have full validator balance (32ETH) at their disposal. Operating AVSes requires both devops skills and collateral. The natural market distribution is that devops skills and collateral are often sets with little overlap meaning Operator and Staker roles are usually taken by different market participants. 
### Standardizing Staker<>Restaking module<>Operator relationship
The market & matching of these parties could be done outside the system, but could be much more efficient when standardized & done within the protocol. There is a lot of transactional cost (in the economic sense) connected with participants being forced to reason about different heterogeneous contractual relationships they might enter into. 
Moreover, from traditional finance we see that the creation of exchanges for trading standardized financial products (futures / options markets) bring a large amount of liquidity & efficiency.

Competition has the relationship between Staker<>Operator standardized, but it is unclear how exactly will Restaking modules be treated by the protocol at this point.  

### Mechanisms for Staker<>Operator matching

##### Mechanisms charts


![[diva restaking matching Drawing 2024-03-27 08.41.58.excalidraw| 1000]]

![[Operator choice mechanism.excalidraw |1300]]

#### Market matching
##### Automatic matching
Operator info 
- Operator fills in his info & metadata (operation location, other additional info)
- Diva monitoring system provides Operator performance data
Staker creates a market order to auction off his collateral to the highest bidder. 
1. He specifies conditions that filter out the subset of operators he is willing to provide collateral to (performance, time in operation, captal, institution / home staker, etc.)
2. His collateral goes to the highest bidder who fulfills the conditions 

- problems 
	- somebody needs to do the matching, there needs to be a trusted party or some kind of consensus mechanism facilitating the matching function

###### Staker's choice
Same as above, but there is no automatic matching. Stakers directly choose Operators they want to delegate to. Solves for the need for some kind of order matching engine. 

#### Independent Restaking modules 
Restaking module is a distinct entity within the system. It pools capital from stakers and allocates it to operators. It is basically a pooling model for Operator<>Staker relationship. 
Each module specifies what type of AVSes will its Operators run, what is the reward & slashing distribution, LRT token type, cooldown periods etc. Basically sets all possible parameters that can be set. It is expected that LRTs are fully fledged projects with their own marketing efforts, terms of service for operators.

The creation / management of these modules could be fully left to the market participants or standardized, with a factory contract, with which would module managers interact, set the module parameters and create their own. 

This can be done in phase 2, when it's clear how does a regular restaking module look like and how to set the parameter boundaries. 


#### Operator choice mechanism 

This mechanism is named such, since operators are the ones making choices and RSMs + AVS are picking the best operators based on their preferences. That is because from the perspective of AVSes they only need to reason about operators and don't have any direct relationship with restaking modules. From the point of view of restaking modules, they also only need to transact with operators and not AVSes.

There are two independent axis / markets on which selection takes place. 
1. Stakers & RSMs allocate funds to Operators
2. Operators apply to operate in AVSes given they fulfil the criteria.


![[Operator choice mechanism.excalidraw |1900]]
##### Actors' actions
###### AVS's actions
1. setting (min) operator requirements - AVSes are setting requirements on Operators they are willing to take. 
	a) example - AVS_1 is willing to take only institutional operators, with tier 3 machines, who have at least 1000ETH restaked
2. setting (max) operator & ETH limits & payment conditions - AVSes are also setting the limits on how many operators they need to secure their system and how much are their willing to pay for their services and what are the payment conditions. 
	a) example - AVS_1 is running an oracle service. For this they need to have at least 100 operators with 98%+ performance, with each one having at least 100ETH at stake and at most 1000ETH, with cumulative economic security to be 50 000ETH.  They are paying 0.001ETH per 1ETH collateral per year and this rate is monotonically decreasing with higher levels of provided collateral. This means for a given security profile their costs will be at most 50ETH/year. 

###### Operators' actions
Operators' job is to subscribe to AVSes they wish to operate.
For each AVS they are setting these parameters: 
1. max amount of collateral they can take for a given AVS, or AVS class
	- example - for oracle AVS_1, operator is willing to take max 1000 ETH of collateral (since this is the operator limit dictated by the AVS).
2. reward share for collateral provision 
	- example - operator_1 sets his take rate(reward splitting logic) to 0.05 for running oracle class AVS, meaning any RSM who wants to allocate their collateral to this operator for running this AVS_1, will get 95% return on provided collateral from the AVS while the operator gets 5%. 
	*NOTICE*: Operator can get allocated collateral from multiple RSMs for the same AVS job.



###### RSM's actions 
RSM needs to monitor Operator offers and allocate their funds based their risk / reward preference. 
1. They choose which operators their delegate thier funds to and how much. They are deciding based on Operator's profile, their performance and their take rate how much to allocate to them. 
   *NOTICE*: RSMs can allocate their funds to multiple AVSes(if AVSes don't explicitly ban it), however, given funds could be delegated to single AVS only once. They can also allocate their funds to operators in advance, since the reward splitting logic is known to the RSMs (set by the operator beforehand for every AVS class).
	- example - AVS_1 has just launched their oracle service and is looking for operators. RSM_1 sees this and is looking for best allocation opportunities across the operator set. Most importantly, it sees which Operators will be able to fulfill the AVS_1 requirements, how much new collateral will they be willing to take and what is their take rate for a given AVS class (oracle services). Based on this observations the RSM_1 will allocate its funds to the Operators with the lowest take rate who are willing to take capital. 

###### effects 

- Restaking modules share only income streams & risks with Operator
	- Operator are open to income stream from multiple RSMs 
		- Operators do not care which RSMs delegate funds to them. 
		- upon allocation, the rewards are split between RSMs and Operator performing given AVS job 
			- based on operator take rate defined by each operator
	- AVSes reason only about Operators, they do not care what is their source of funds
		- one operator can have funds allocated by multiple RSM 
	- RSMs reason only about Operator performance & safety 
##### AVS job lifecycle 

Let's use the example above. 

1. Job publishing - AVS defines conditions for a new job for an upcoming epoch and publishes them
	1. AVS_1 wants to launch an oracle service. For this they need to have at least 100 operators with 98%+ performance, with each one having at least 100ETH at stake and at most 1000ETH, with cumulative economic security to be 50 000ETH.  They are paying 0.001ETH per 1ETH collateral per year and this rate is monotonically decreasing at higher levels of provided collateral. This means for this AVS job their costs will be at most 50ETH/year. 
2. Operator job subscription - Operators subscribe to the new AVS_1 job
	1. RSMs delegate funds to operators, this could be done before the job has been published (RSMs know operators' take rate for oracle class jobs), or when they see the job is published and they can successfully allocate funds.
	2. If there is an oversubscription of Operators for a given job, depending on a reward distribution logic of a particular job, some of the operators may be dropped. This oversubscription is a signal for the AVS to lower the rewards for this job in the next epoch
3. Job activation - AVS_1 job activates 
	1. At this point the oracle service becomes active and starts paying out rewards. The rewards are streamed and divided first between all the operators running this job. Afterwards each operator's stream is than split between operator and RSMs which provided the collateral for this job, based on operator's take rate. 

AVS Job constrains 
- Rewards cannot be lowered in a given epoch
	- Reward for a given job in a given epoch can be increased in the time window between publishing and activation but cannot be lowered. This is to avoid unnecessary timing games and make operator's life easier, since once they subscribe to a job, they know the minimal amount they will receive.
- Amount by how much can rewards be lowered in next epoch is capped (e.g. 80% of previous epoch)
	- If operators do no action they automatically continue with the job operation in the next period, given their min. reward from the job (set internally by the operator) is higher than the reward for the next epoch. 
	- Operators are expected to be much more passive actor than AVSes. In practice this is to ensure that AVS job rewards can adjust to changing market conditions while not requiring operators to constantly monitor their job subscriptions. 
- ? For any given epoch Operator set is constant (to make things simple)
	- If operator / AVS owner want to discontinue running a given Job, they must signal to the network that he wants to discontinue his operation in the upcoming epoch.


##### Benefits 
- No coupling between Operators<>RSMs
	- Since operators do not choose between RSMs, they cannot be held hostage by them.
- No coupling between AVS<>RSM (good risk separation)
	- This is also extremely beneficial for AVSes from security perspective. They do not need to make any deals with RSMs directly and take into account what other AVS modules do the operators inside a given RSM run. AVSes see what other AVS modules do operators run and since they allocate directly to operators, they can choose their allocation criteria which could exclude collateral used to exclude other AVS modules they may deem too risky. 
		- e.g. New oracle service wants to launch their job, and they want to exclude all operators' collateral already subscribed to a given data availability service they deem risky. Operators will still be able to subscribe to both jobs, however, they need to allocate different collateral to both. This allows AVSes to reason about the risk they are willing to take if they are willing to pay the premium price. 
- Explicit free market mechanism ensuring better capital efficiency
	- Since roles in this system are decoupled and clearly delineated this leads to overall more competition and efficiency
	- RSMs do not hold operators hostage within their module which removes the advantage of big RSMs, puts everyone on the same footing and ensures better prices for the AVSes. 
	  
## User flows


### AVSes
**Role: Consume Operator services & collateral**

1. AVS integrates with DIVA
	- provides binaries, goes through audits, deploys & tests solution on testnet
2. AVS operator onboarding 
	- pull method - AVS confirmation is not needed (Eigen layer uses)
		- AVS provides eligibility requirements for Operators to join
			- these would be structured in a uniform format(->provided by Diva) and published in a town square(some type of P2P network) so that Operators can easily see available offers and apply to operate on the AVS. 
			- This allows also for semi / fully automatic Operator onboarding 
		- Operators apply to be a part of the AVS
		- AVS accepts operators
			- acceptance could be fully automatic, if eligibility requirements are satisfied manual, when explicit confirmation of every operator is needed. This is defined by the AVS  
	- push method - AVS conf. needed
		- Operators apply to operate a specific AVS
			- operator details would be in structured in a uniform format(->both format & data provided by Diva protocol) and published in a town square(some type of P2P network) so that AVSes can easily see available offers and bid for operators. 
				- ? will we allow price bidding? (some kind of auction second price / dutch)
		- AVS picks specific operators from the applicants
			- acceptance could be fully automatic, if eligibility requirements are satisfied and AVS has a clear ordering method for operators or manual if explicit confirmation of every operator is needed. This is defined by the AVS  
3. AVS<>Operator running
	- payments for operator services are streamed based on specified logic 
	- Operator performance is monitored
4. Operator exits
	1. Operator voluntary exit (initiated by the operator)
		- Operator wishes to exit his AVS operation, he initiate the exit process by calling the AVS exit function 
	1. Operator forced exit (initiated by the AVS)
		- performance related
			- specified by operator ejection code 
		- not performance related
			- AVS decreasing operation code 
				- AVS decides it needs less economic security, which results with some operators' collateral being released or operators being exited from the AVS
				- ?allowing for arbitrary operator exits 
					- ?can AVS arbitrarily exit any Operator they wish? (e.g. due to operator jurisdiction)
5. AVS termination 
	- AVS terminates its service and winds down its operation
		- specified by AVS terminating operation code

### Operators
**Role: Provide Operator services**

1. Operator joins the network by running Diva node & providing base divETH collateral
2. Operator deposits / acquires from restaking module additional collateral
3. Operator searches for or is approached by AVS
4. Operator applies to operate the AVS(?sending tx) & is approved
5. Operator starts running AVS
6. AVS<>Operator running (the same step as described above)
7. Operator exits (the same step as described above)


### Stakers
**Role: Provide collateral**

1. Staker buys LRT token 
   OR 
   Staker selects Operator / Operator set to whom he delegates his funds 
2. Sells LRT on open market
   OR 
   Withdraws funds from LRT contract
 
#### Actions
- Buying LRT token4
	- LRT issuer manages AVSes used?
		- -> check competition 
		- picks AVSes underwritten 
			- picks operator sets supporting all AVSes???
				- not necessarily, how does the matching process work in eigenlayer? 
					- ? how does the operator <> AVS matching work? 
						- AVS selects operator? 
							- how is it coordinated? 
								- 4
- Selecting restaking collective 

### Restaking modues 
**Role: match operators <> stakers**

## Operational requirements

### System requirements

#### Payment logic
- payment logic - ?in protocol payment? (it is probably worth the added work, Operators are guaranteed to get paid)
	- Pros
		- Higher payment guarantees for stakers + operators
	- Cons
		- more work, added complexity
	- The payment logic should be quite homogeneous across the AVS. Simple payment streaming across time would seem to be sufficient. AVS defines what rate is it paying. This can be done on per Operator Basis, where minimal col. is required and the size of the payment is fixed. - 
		  - fixed payment example
			  - AVS runs an oracle service and wants 500 independent operators. To ensure high cost of corruption, the minimal operator collateral is set at 50eth and the payment for operation is fixed at 0.5ETH/year (1%) streamed across the year
		  - pro rata payment example  
			  - AVS runs a data availability service. There are various tiers of Operators, small, medium, large all of them can participate, providing different level of resources, warranting different levels of pay. 
			  - AVS runs and oracle service and targets some level of economic security, let's say 100 000ETH. AVS can choose to pay based on Operator's collateral in stake. There could be upper and lower limits for this. e.g. Operator of this AVS can have in stake at least 100ETH and at most 5000ETH. where his payment depends on the size of the stake.   
	  - needs to get built (all AVSes can share this, no matter their final logic)
		  - payment streaming mechanism 
		  - operator inactivity punishment logic  



#### Performance tracking
Performance tracking is crucial for AVSes to be able to reason about operators, for us to have a competitive set of operators, for the system to be able to hold operators true, and punishing them or exiting if need be. 

### Operator's Operational requirements

- !Run diva node (compulsory)
	- profit
		- native diva profit
	- payment
		- in protocol payment
	- collateral
		- native diva col. requirements 
			- ? can collateral for this be used for other modules? Pros(better cap. efficiency), Cons(collateral too small in case of slashing)
				- -> do not recommend this ATM
- Run various AVS binaries (optional)
	- profit / payment
		- ?determined by AVS?
			- AVSes HW requirements could be very heterogenious, spanning simple API verification + signing (oracles), actual running binaries, storage of large files, computing ZK proofs etc. For this reason it may make the most sense to leave the pricing to the AVS
				- where we could help
					- develop reusable payment streaming modules 
		- still enforced within the system 



## System Modules
### AVS module

Every AVS in the system can is made of few parts:

AVS builder provides:
- binary of their software to run 
- smart contract functionality 
	- slashing code (slashing logic can be standardized) 
			- objective (decidable by fraud proofs)
				- example
					- double signing
				- slashing mechanism
					- slashable event can be reported by anyone to the slashing contract, contract then slashes the affected party (same as in ETH staking)
			- subjective (not decidable by fraud proofs, usually bringing external data onchain(oracles))
				- example 
					- oracle solutions
				- slashing mechanism
					- escalation game played by the AVS token holders (optimistic oracle mechanism, [like UMA protocol](https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work))
						- ?vote could potentially be elevated to DIVA holders as the last round of voters
			- 
	- revenue distribution code 
		- specifies how revenue is distributed amongst protocol operators
		- -> this could potentially be also provided by the Diva protocol
		
	- operator ejection code 
		- specifies under what conditions will operator be kicked out of the operator set 
			- not reaching performance targets
			- any other reason why AVS needs to terminate operator pragmatically
	- operator voluntary exit code 
		- specifies the process & fees(if any) & cooldown period for an operator who wishes to initiate exit from the AVS
	- AVS decreasing operation code 
		- ?do we allow AVS to arbitrarily force-exit operators? 
	- AVS terminating operation code 

Diva protocol provides:
- Guidance in building AVS
	- uniform interface to interact with operators
	- Marketing support
	- Partner Auditors & risk assessment
- operator pool
	- high quality operators
	- performance monitoring 
	- tooling to help choose & filter appropriate operators
- veto committee 
	- explanation
		- committee of people from within the ecosystem to Veto slashing 
- testing the AVS before launch
	- explanation
		- testnet with operators willing to stress test the solution
	- features 
		- testing the slashing logic within the heterogeneous testnet environment
		- 

### Staker<>Operator module 
- specifies Staker<>Operator relationship
	- functions
		- rewards
			- rewards splitting between Staker<>Operator
		- slashing
			- how are losses distributed 
		- depositing 
		- withdrawing
			- under what conditions can staker withdraw
				- cooldown period, fees, etc.
	- form
		- ?smart contract with predefined functions where each operator / restaking module can specify necessary variables such as rewards, slashing cooldown period etc. 

## Tokenomics 

### Token Uses
- Governance token 
	- needs to decide on the most important decisions
- capture fees from AVSes
	- some % of all AVS payments streamed to Operators (?0.1-1%) -> check Eigenlayer fees.
## Governance 

### Principles "minimal viable governance"
The idea is to have as few decisions as possible being voted on by the governance but no fewer.   

- Vote on few essential issues to avoid voter fatigue
- Governance should have as clearly specified its mandate as possible, both to avoid easy governance takeover by some group of holders and to avoid Voter fatigue 
- Token **value does not depend on large governance capabilities**, but on good value capture of the token
	- It is possible (and preferrable IMO) to have "minimal viable governance" while having good value capture 


### What are the questions / process needed to be decided by the protocol? 

#### Necessary 

- AVS onboarding 
	- defining onboarding process - audits, testnets, rewards etc.
		- see eigen layer criteria 
			- https://docs.eigenlayer.xyz/eigenlayer/avs-guides/how-to-build-an-avs
			- 
	- final green light
		- ? is governance needed for this? 
- Slashing 
	- Veto council - council that can veto a slashing event 
		- needs to be 
- Operator monitoring 
- Specifications & Stadards for AVSes (see AVS module section)
- 
#### Optional 
- restaking explorer 
#### What should be the decisions being voted on? 

- General
	- ratifying various working groups & its members
		- working group - group of people with a clear mandate, KPIs & responsibilities 
			- e.g. AVS onboarding wg
				- mandate 
					- make AVS onboarding process clear & transparet & easy
				- areas
					- create & adjust onboarding process 
					- provide support to AVS teams
					- making sure AVS have fulfilled all the requirements to be onboarded & onboard them

- Slashing 
	- ratifying Veto council 
	- 





