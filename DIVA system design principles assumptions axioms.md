# DIVA system design principles assumptions axioms

- [[#System design|System design]]
	- [[#System design#principles|principles]]
	- [[#System design#Ideas|Ideas]]
- [[#Tokenomics|Tokenomics]]
	- [[#Tokenomics#Principles|Principles]]
- [[#Agents / Players|Agents / Players]]
	- [[#Agents / Players#Principles|Principles]]
	- [[#Agents / Players#Incentives|Incentives]]
	- [[#Agents / Players#Intersecting roles|Intersecting roles]]
	- [[#Agents / Players#Observations|Observations]]


## System design
### principles
- system design should not be dependent on tokenomics to function if possible
	- + success not dependent on tokenomic design 
	- + greater freedom in tokenomic changes 
	- + less entanglement == easier to reason about the system
- tokenomics should be the steroids to already good design 
	- will not make shit product work in the long term
	- can significantly boost growth, help decentralize system, give different desired properties 
- Be explicit with each mechanism what goal should it achieve, then compare if it is aligned with incentives of rational agents. 
	- Have a clear framework of different mechanisms used in the system, roles & agents 
- Design should be such that the strategy of honest agent is also the most rational. 
	- We should not expect the honest participants to forgo profit and behave altruistically. 


### Ideas
- Long term **success of the project is the most important** aspect necessary (but not sufficient) for DIVA token value accrual
    - How can our tokenomics support ecosystem growth?
    - How to measure success?
        - Is ETH TVL good measure for network success? If so how to maximize it?
            - How elastic is capital in the system?
                - If we introduce short term incentivization programs, how much of the liquidity will be sticky?
                    - Can be tested with limited / pilot programs
- the ONLY way to bring value to the token is increase demand or lower supply
- Token **inflation has no effect**(with caveats) on the system value, it only redistributes ownership
- **Direct profit capture is best + most straightforward** long term capture mechanism. It has the least amount of unintended consequences & creates long term structural downward pressure on the supply, most direct way how to increase token value long term.
    - it does not matter (with caveats) if it is paid out or burned(with caveats). -> ? can it be observerved empirically? 
- Various lockups farming schemes work by creating demand / lowering token supply



## Tokenomics 

### Principles 
- primary expectation of the token holder is that 
	- token value is tied to protocol success 
	- this should be reflected in the token value 



- tokenomics should not decrease agents' utility if possible 
	- it should not make the use of the system harder to use for some agent or less capital effective 


## Agents / Players

### Principles 

- Roles should not be grouped by force if possible 
	- reasoning 
		- worse product for different agent groups
		- harder to reason about the system overall 
	- counter example - RocketPool requires *Operators* to be also *Token speculators* by requiring RPL as collateral  
### Incentives 

Primary & Secondary incentive definition - Incentive that always take precedens before secondary and it is the main decision driver. If there is conflict between Primary and Secondary primary always wins. 



- Operator
	- primary 
		- getting yield for providing time & hardware. 
	- secondary 
		- ease of operation
		- risk undertaken 
- Staker 
	- primary 
		- getting yield on ETH for providing capital, **size** of the yield is the main decision driver
	- secondary (?primary for some)
		- risk minimisation 
		- conscious of VaR(Value at Risk)
		- low yield variance 
		- integrations 
- DIVA holder (investor / speculator)
	- primary 
		- Getting capital returns on DIVA token. The main expectation is two fold. Protocol will be successful and this success will translate into the value of his holdings (irrelevant if by inflation / redistribution or capital gains,(capital gains prob. better due to tax reasons))
	- secondary 
		- Being part of the community, cool crowd, group that is ETH alligned. 
- Coordinator 
	- primary 
		- getting yield on ETH for providing time & hardware. 
	- secondary 
		- ease of operation
		- risk undertaken 
- Delegator (delegates ETH to the operator)
	- providing ETH (DIVA) to the operator
	- primary 
		- getting higher ETH yield, undertaking Operator's risk 


### Intersecting roles 

- Operator + Staker 
	- neceserally grouped due to collateral requirement


? do we expect most Operators to be also Coordinators? Does it require different skillset? `shamirQ`

### Observations 

- Operator is always grouped with Staker role
	- Only viable reason how to have trustless Operators in the system. 


- ? Do we want to group Operator & Token speculator roles? 


- What actions are required from Diva investor if any? 

