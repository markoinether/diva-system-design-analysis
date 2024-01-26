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