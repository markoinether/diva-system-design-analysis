# Diva system control & growth mechanisms analysis


- [[#Overview|Overview]]
- [[#Definitions|Definitions]]
- [[#Variables to target|Variables to target]]
	- [[#Variables to target#$TVL / TVL_{potential}$|$TVL / TVL_{potential}$]]
	- [[#Variables to target#$TVL_{target}$ - The targeted TVL|$TVL_{target}$ - The targeted TVL]]

## Overview 
This analysis tries to identify what would be good variables to target and analyzes their effects. 


## Definitions

$TVL$ - TVL in ETH deposited into the system  
$TVL_{potential}$ - Max TVL that system can absorb at current CoS


	## Variables to target 
### $TVL / TVL_{potential}$ 

$TVL / TVL_{potential}$  $ratio$ (corresponds to $s_a / s_p$ also see [[diva-system-design-docs/system-design/Diva rewards allocation analysis#operator / operators rewards -> dynamic (stakers / operators rewards -> dynamic)]])

- motivation
	- the motivation is to ensure that new stakers can always come and stake and the system has enough capacity
	- secondary motivation is for the system keep it's randomness in share distribution, for which keeping this ratio is important 
- effects / properties 
	- the lower the better, if 80% means, TVL is 80% of the system capacity 
	- is more always better? Does more mean more decentralization? 
		- at $\lim_{ratio\to 1}$ randomness is lost, anyone becoming available gets all the shares
		- at $\lim_{ratio\to 0}$ best randomness, vast majority of TVL is unassigned 
			- how much is enough? 
				- does the utility map to  sqrt-like function ($\sqrt{x}$) ? 
	- ? Does **size** matters? 
		- should the ratio target be higher as system accrues more TVL? 
			- logic would be that the larger the network there is more randomness in the share distribution naturally so the the ratio could be increased 
		- should the large network operators holding large amount of stake be more trusted than the small ones? 
			- If so, the size can be modeled by decreasing collateral requirement 
	- ? Does **time** of operation matters? 
		- Perhaps, but only if operator is doxed
			- Perhaps it may be true that OG operators are "more doxed" than new ones, all else being equal, presuming the  "doxed" property is not a boolean but a continues function 
		- To say that OG anonymous operators should be more trusted is a strong assumption
- mechanisms helping with reaching the target 
	- Increase / Decrease DIVA operator rewards (as a ratio of overall staking rewards) based on this ratio 
		- Is this gamable? 
			- Yes, if CoS can be changed quickly (solvable)
				- Changing CoS quickly is a problem that needs to be addressed, affecting multiple mechanisms
		- Is there a downside to this?
			- Not really, dilution of DIVA holders by new rewards perhaps, but one could argue that the whole security of the system & value of the product hinges on it's security. While $value_{redistribted}<value_{gained}$ all is gut. 
	- Increase / Decrease ETH operator rewards on the stakers / operators rewards axis
		- Is this gamable?
			- same as above 
		- Is there a downside to this?
			- Not if the changes are not sudden, $divETH$ usecase as investment vehicle must be conserved. 

### $TVL_{target}$ - The targeted TVL 
As the name suggest, we could target specific num. of TVL in the system. 

- motivation
	- this should allow us to grow TVL predictably, not overpay with token incentives, while insuring the targeted growth 
- effects / properties
	- Large TVL increases improves the product by increasing it's usability in DeFi, brings ability to sell / buy in bulk makes it a viable investment candidate for institutions.  
- Targeting mechanisms 
	- Increase / Decrease DIVA staker rewards based on the delta of target and reality 
		- Is it gamable? 
			- Staking with DIVA to increase APR + automatically dumping the token
				- effect 
					- Increases TVL
					- Creates sell pressure on DIVA 
					- Stakers have no exposure to DIVA thus allignment to the project 
				- mitigation 
					- lock newly farmed DIVA (*perhaps have curve-like locking dynamics?*)
						- prevents automated farming strategies 
						- forces stakers to be long term holders 

