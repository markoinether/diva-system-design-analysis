# Diva system critical issues analysis

- [[#Overview|Overview]]
- [[#Software failure|Software failure]]
		- [[#Solution|Solution]]
- [[#Attack vectors|Attack vectors]]
	- [[#Attack vectors#Slashing|Slashing]]
		- [[#Slashing#Accidental / Involuntary slashing|Accidental / Involuntary slashing]]
		- [[#Slashing#Premeditated / Voluntary slashing|Premeditated / Voluntary slashing]]
			- [[#Premeditated / Voluntary slashing#Assumptions about the attacker|Assumptions about the attacker]]
			- [[#Premeditated / Voluntary slashing#Attack overview|Attack overview]]
			- [[#Premeditated / Voluntary slashing#Prerequisites|Prerequisites]]
			- [[#Premeditated / Voluntary slashing#Steps|Steps]]
			- [[#Premeditated / Voluntary slashing#Preventions|Preventions]]
		- [[#Slashing#Other notes & questions|Other notes & questions]]
	- [[#Attack vectors#MEV stealing|MEV stealing]]
			- [[#Other notes & questions#Attack overview|Attack overview]]
		- [[#MEV stealing#paradigms|paradigms]]
			- [[#paradigms#attacker is a solo proposer|attacker is a solo proposer]]
			- [[#paradigms#attacker is NOT a solo proposer|attacker is NOT a solo proposer]]
		- [[#MEV stealing#Questions|Questions]]


## Overview 
This goal of this analysis is to identify **system critical issues** and **all attack vectors** while analyzing the worst possible attack for each vector. 
The idea behind focusing only on the worst possible cases for each attack vector is that It should be sufficient to analyze only the worst possible scenario as all other cases for the same attack should be a subset of the one analyzed and strictly less worse than this one. 


## Software failure

- ETH clients
	- If Ethe EL / BC client have issues this is an issue for the whole ecosystem and can be expected to be approached on Ethereum wide level, the same cannot be said for diva client
	- Supermajority - posing risk
		- Geth
			- -> ? evangelize not using Geth to not have supermajority within the network + help overall Eth staking decentralization? 
			- effect - high, medium to recover 

- DIVA validator client 
  all other parts of the stack have redundancy in terms of multiple clients, zero hypothesis would be that client distribution reflects that in Ethereum staking. 
	- **key shares leakage** - seems like the worst possible case of client failure 
		- effect - critical, hard to recover 
			- attacker can collect key shares of other validator clients, he could overtake the network steal MEV or cause correlated slashing. Very hard to recover from this. 
		- what can be done to minimize this as much as humanly possible? 
	- malfunction - client malfunction resulting in mass correlated slashing 
		- effect - high, easy to recover 
	- performance failure - some type of performance failure
		- effect - medium, easy to recover
			- the worst result would be correlated inactivity leak. this type of issue should be easy to recover from, by upgrading / downgrading the clients 

#### Solution
- Short term 
	- do all possible security measures possible in the design & audit process 
- Long term 
	- Aim for multi-client landscape. 



## Attack vectors 

### Slashing
The worst attack vector in our system is to cause slashing. This is because fundamentally Operators have strictly less at stake than the capital they operate on resulting in the classical case of principal–agent problem. 

#### Accidental / Involuntary slashing 
This type of slashing (if we disregard software failure analyzed above) is strictly better than Premeditated / Voluntary slashing.  Even though many analysis focus on this, this problem is it not an issue, firstly there already is reasonably good sample of accidental slashings to get some probability range, secondly however big the upper range of the probability is, the probability of the failure of the cluster threshold is $P(P(accidentalSlashing)^{clusterTreshold})$ resulting in our case to be $P(P(accidentalSlashing)^{11})$ which makes it practically non-existant. 



#### Premeditated / Voluntary slashing
This attack is seems to be the worst possible attack with regards to slashing. It is both realizabe and rational.  

##### Damage size
? what is the max damage premeditated slashing can cause?
- 2 slashings?
	- ? can there be two slashing, if an attacker times his attack well? 
		- 

? how realistic is it that attacker can cause correlated slashing? 
- not realistic at all
	- attacker needs to control large % of DIVA network, while DIVA needs to have large ETH network share
	- 


##### Assumptions about the attacker
It is enough to presume that attacker is a rational, not necessarily maximising harm to the system but only his payoff.  

##### Attack overview 
Attacker gains control over threshold of shares of some num. of validators. He then shorts DIVA, threatens to slash validators, slashes the validators causing some degree of panic resulting in DIVA price drop, closes his short position and profits. This attack is profitable while $Profit_{short} - Cost_{slashedCollateral}>0$. 
It is important to note that non-DVT trustless staking solutions are constantly under threat of this attack and have no answer to it. 
AFAIK this attack has not taken place yet. 

##### Prerequisites 
- Large working capital
	- ? how large 
- Liquid DIVA derivatives market 
	- ? how much DIVA could he reasonably short? 
		- -> look at LDO token, determine if it can be shorted in bulk 
- Control over validators 
	- ? What is the best (cheapest) way for the attacker to gain control over significant % of the network? 

##### Steps 
1. Attacker shorts DIVA
2. Causes (mass / correlated) slashing 
3. Profits 

##### Preventions 


- Liquid DIVA derivatives market 
	- If DIVA is successful there is no practical way of preventing this to take place
		- -> We could get some idea from historical data of a time window we have until DIVA is shortable in size.    
	- Using DIVA as collateral, makes attacker's costs lower. 


- Control over validators 
	- solutions / things to do
		- NOs need to have control over less validators than is their cumulative collateral 
			-  Is this realistic? 
			- The better randomness in the share distribution, the better this property
	- observations 
		- for the network it is important that $OperatorOwner$ has only one $DivaOperator$. This is because if true all of his collateral is slashable. 
			- It follows from this that larger Operators should pose less security risk for the network than smaller ones. 
		- ideas / recommendations 
			- We should be ready & public about being ready to slash all $validatorShares$ connected with the attacker to discourage this in the first place. 
				-  ? shamirQ 
					- will the network have some view over which shares have signed onto the specific duty? 
			- Have NOs self report data about their operation (similar to [this proposal](https://ethresear.ch/t/how-optional-non-kyc-validator-metadata-can-improve-staking-decentralization/17032)). NOs could report pseudoanonymously the which Diva operators they control. This is important so that all their collateral is potentially slashable by the protocol.  
				- The ideal case is that majority of the big NOs participate thus most (70+%) collateral is attributable, we can slash all attacker's operators if attributed, or reason about the max collateral controlled by the attacker (30%). 
							- if he controls 30% of shares and distribution is random it is still good, his validator control is ~1%. (see [[Diva share distribution analysis)
				- + public accountability for the big players 
				- + players cannot pretend to be other players 
				- - explicit knowledge of network topology to outside player (government, other corrupting)
					- ? pseudo-randomness may solve this  
			- **Maximize randomness in the validator share distribution**
			  Under max randomness the attack is the most costly (see [[diva-system-design-docs/system-design/Diva share distribution analysis]])
				- Prevent "validator share fishing" (see below)




#### Other notes & questions 
- network attack causing mass (correlated) slashing (grieving scenarios)
	- rationale 
		- attackers shorts DIVA causes panic then profits 
	- ? how much DIVA could he reasonably short? 
		- -> look at LDO token, determine if it can be shorted in bulk 
	- ? If a slashing happens what would we do? 
		- With what precision (if any) can we tell which NOs signed the slashable offense? 
			- ? are other cluster participants / NOs keeping partial signatures after the round is over? 
				- if so for how long? 
		- ? are we ready to take collateral all the operators of the slashed validator?
			- potentially 5/16 could be honest




### MEV stealing 

##### Attack overview 
attacker adjust his nodes once juicy MEV comes he steals it, shuts down the participating nodes and spins up new ones. This attack is not stealing principle from the stakers but yield, which is less problematic.  
$profit = MEVReward - OperatorCollateral$
**Maximizing Operator Collateral**
If attacker is controlling the cluster threshold he can steel MEV. 
The obvious defense is to have an open threat to slash attacker's collateral and eject him from the network. 

> ? are we ready to do this? we should communicate it as soon as possible. 

To maximize $OperatorCollateral$ we should maximize the randomness in the validator share distribution. For more see [[diva-system-design-docs/system-design/Diva share distribution analysis]]. 

#### paradigms 
##### attacker is a solo proposer 
attacker proposes blocks without input / veto from other nodes 

- attacker is a block proposer block content is not checked by other nodes 
	- signatures from other participating nodes are required 
	- this should currently not be the case, there should be a merkle proof of MEV reward + address included with the header for other cluster cosigners to check. 
- attacker controls cluster threshold 
	- the only prevention here is to make it costly for the attacker to acquire threshold
		- have great randomness
		- ?discourage many operator in the network? 
	

##### attacker is NOT a solo proposer 
attacker has to take into account input from other nodes, they can veto his proposal 

**prerequisites**
other nodes need to get additional information about the block they are about to sign. By default they only know `block_header` and relay which has signed it.  

- information shared with cosigners 
	- reward tx (showing fee recipient address + fee amount) + merkle proof (requires additional data from relayer)
		- co-proprosers can check 
			- relay 
				- there could be condition only to accept specific relays 
			- builder 
				- certain builders could be excluded, there does not seem to be any benefit in this. 
			- fee recipient address 
				- boolean check, only if address match expected address co-signers sign
			- fee amount
				- threshold check, co-signers can make a condition to sign only if the amount is > 90% observed mev reward 
					- additional sanity check on the size of MEV reward
						- -> if the MEV reward claimed by the proposer is significanlty lower than what other cluster cosigners see, they do not sign the header
							- this does not fully mitigate the issue, but curbs the benefit to the amount (10%) tolerated by the cosigners that the MEV in proposed block can differ from cosigner-observed MEV reward  
								- to steel just a part of MEV in this way is not easy, requires coordination with both relayer + builder 
	- onchain whitelist (requires to be respected by the relayers)
		- an onchain mapping (`validator_pk` -> `FEE_RECEPIENT_ADDR`) with a time lag to push update through
			- effect 
				- proposer does not have the power to control `FEE_RECEPIENT_ADDR`
				- MEV can still be stolen if not included in the coinbase tx 
					- to steel MEV requires coordination with both relayer(to pass the correct builder) + builder(to give reward in another tx) 
	- MEV_boost adds `FEE_RECEPIENT_ADDR` field into a message that relayer is passing to proposer along with block header (requires software update by flashbots team)
		- this message could include `FEE_RECEPIENT_ADDR` and `FEE_AMOUNT`
			- effect 
				- proposer does not have the power to control `FEE_RECEPIENT_ADDR` and `FEE_AMOUNT`
				- MEV can still be stolen if not included in the coinbase tx 
					- to steel MEV requires coordination with both relayer(to pass the correct builder) + builder(to give reward in another tx) 




#### Questions 
? Does the network know who is the proposer for a particular block? 
	- Is there a reason not to fully slash the proposer?  
- ? Does the network know which cluster participants co-signed the block? 
	- If not, honest nodes would be punished if they are a part of byzantine cluster 
	- DIVA nodes could keep temporary database of partial signatures of other nodes. Hence slasheble offence could be proven.
		- ? Is this realistic? - Motivated attacker could modify the gossip algo, to gossip certain messages only to his nodes 
? are we ready to fully slash all cluster nodes? 

