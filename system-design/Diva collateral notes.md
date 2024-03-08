# Diva collateral notes


## Preventing DIVA dump notes 

- questions 
	- Can we have lockups for grants? 
		- let's do that 
	- What are the lockups at launch? 
	- What is the circulating supply? 
	- 


- next steps
	- 25-50% of instant supply seems huge, could kill the token, investors will understand this 
		- Create lockup plan, have call with investors work with them on reasonable token schedule
			- communicate to them that's it is in everyone best interest to have lockups
				- come up with some reasonable plan 
	- ! position DIVA as governance token with future potential
		- ? include 0 protocol fee in the code 
			- provides future exp. of profit (like UNI)
	- Token distribution 
		- Introduce veToken with large initial rewards, to capture supply 
			- This would quickly deflate, targeting some amount of locked tokens 
				- reasoning, 
					- is good token distribution to motivated ecosystem participants 
					- we need significant voting power for the governance 
		- ! no additional token allocation without lockup 


Other lockups 

https://token.unlocks.app/lido-dao
![](https://i.imgur.com/FeYzADK.png)

![](https://i.imgur.com/1mpQ8Y8.png)


![](https://i.imgur.com/VunmXBi.png)


> Raul CS, [3/1/2024 4:23 PM]
> I'll try to work a bit the numbers and pass you something more detailed
> 
> Raul CS, [3/1/2024 4:23 PM]
> as of now
> 
> Raul CS, [3/1/2024 4:24 PM]
> 1. I can predict the unlock but hard to tell reg. the real selling pressure; I'm working on the assumption of this range: 
> 276,955,166 Best case scenario 
> 443,086,000 Worst case scenario
> 
> Raul CS, [3/1/2024 4:30 PM]
> 2. this a bit tricky as there was non binding commitment and there are no proper "lock-up" terms regarding the distribution of the Diva tokens... as overall ballpark we can say that:
> 
> Raul CS, [3/1/2024 4:42 PM]
> - preliminary commitments should range between 27K ETH to 57K ETH (leaving Octant aside as they have not been promised any grant) 
> The terms of the DIVA token distribution were not clearly defined (I have to work with them on that all of them have confirmed their intention to deposit the ETH but we have not confirmed yet the distribution mechanism).
> As it is now they may expect to receive all the tokens immediately upon depositing that ETH (expecting to deposit that around 45 days upon mainnet launch) in case of an initial distribution it would imply that they have aprox. 30M DIVAs ready to be used as collateral 
> One of the non binding commitments refers a linear distribution of 60DIVAs per ETH staked ... buy again all is pretty open
> 
> Raul CS, [3/1/2024 4:51 PM]
> not within Diva core, but we are exploring its usage in the delegation module (which IMHO makes total sense) I'll try to focus a bit on that on my way back home so we can discuss it next week and try to come with a final model :)
> 
- Should collateral be used at all? 
	- what are the downsides? 

- what levels of collateral are used 



- how not to get diva directly compared to eth? 


- how does the collateral function work for rocketpool? 


- how can we make it feel like DIVA gives bonus boost to rewards? 


- -> check LDO vs RPL 
	- mCAP vs TVL 

#### Rocketpool 

![](https://i.imgur.com/qsKz2Xa.png)

https://defillama.com/protocol/rocket-pool?mcap=true&tokenLiquidity=false&fdv=true&denomination=ETH&usdInflows=false&tokenPrice=false

![](https://i.imgur.com/mWSdkZq.png)
https://dune.com/web3academypro/rocketpool-tokenomics



![](https://i.imgur.com/fIAaKx8.png)

2024-03-04

RPL lock
$324M / 92680ETH -  at $31.87 RPL, $3,495.90ETH 


Rocketpool is suspect to this harmful feedback loop, where the lower the RPL price goes, the more it discourages old stakers to expend their operation due to their negative effective rewards. Since operators are forced to hold RPL in some direct ETH value, if the price of RPL goes down they loose both RPL rewards, as well as capital loss. 

Takeaway
We need to avoid in any communication creating direct link between DIVA & ETH collateral. DIVA collateral should be considered as a collateral boost,



#### Lido


![](https://i.imgur.com/3vU8bX2.png)



#### Stader 

![](https://i.imgur.com/GhTAJ0V.png)


#### Staking 


![](https://i.imgur.com/EfuwLq4.png)


![](https://i.imgur.com/jGsIndw.png)


#### FDV / TVL ratio 

Last year
Rocketpool 0.15 - downtrend in last year range(0.9 to 0.15)
Lido 0.1 range(0.09-13)
Stader - downtrend in last year 0.25



##### Stader stats 
2024-03-06
circ. supply  37,652,645
price 1.10USD
ETH 3,817.78 
TVL 133798 ETH

fully-dil-Mcap/ETH-TVL ratio 165,509,314/(655*10^6) = 0.2526

Large difference between these two 

| Market Cap | $41,545,757 |
| ---- | ---- |
| Fully Diluted Valuation | $165,509,314 |


2,710,581 SD bonded -> 2,710,581/37,652,645 -> 0.0719
https://dune.com/stader_labs/node-operator-dashboard

ETH TVL 
https://dune.com/stader_labs/ethx-general-metrics


2024-03-07
TOTAL eth staked 29,100,796
stader eth staked 133,655


Other Defi 
aave 0.17
compound 0.22

-> Stader has very little bonded SD ~7%, does not seem to have much of a negative price impact 
#### RPL locked 

What effect does locking the token as a collateral have on the system? 

How stable is the tvl ratio??? 
- not stable at all 

How does it compare to stader? 

stader 
- 4eth ethbod 
- + permissioned operator set 
- tvl  ration 0.18-25 for the past year 
- 


if so, why lending protocols have so much more? 


317/625M = 0.5

does 50% lock give +50% additional  mCAP???? 

### How much DIVA lockup will end up in the system 


TVL at start 
-> ?what is the collateral TVL 
-> ?what is the TVL 



```
$ python rocket_op_collateral.py 
Total Sum: 265920
Total Mean: 96.90962099125365
Total Median: 24.0
Total datapoints: 2744
Datapoints with value larger than 15: 2417
Sum for datapoints <= 15: 2616
Mean for datapoints <= 15: 8.0
Median for datapoints <= 15: 8.0
Datapoints with value <= 15: 327
```

### All links 

https://www.coingecko.com/en/coins/bitcoin
https://www.coingecko.com/en/coins/diva-staking
https://www.tally.xyz/gov/diva
https://www.tally.xyz/resources
https://etherscan.io/token/0xbfabde619ed5c4311811cf422562709710db587d#balances
https://etherscan.io/address/0x4ebb20995b6264b4b1e25f4473a4636cdb6a9790#readContract
https://etherscan.io/token/0xbfabde619ed5c4311811cf422562709710db587d?a=0xc6b25ea82cc00304890ba0d071dfc0514b1bb178
https://etherscan.io/token/0xbfabde619ed5c4311811cf422562709710db587d?a=0x234d63d2ddd66e6f43095af0e7250704941d28b8
https://etherscan.io/address/0xc6b25ea82cc00304890ba0d071dfc0514b1bb178
https://etherscan.io/unitconverter?wei=1000000000000000000000000000
https://www.coingecko.com/
https://www.coingecko.com/en/coins/frax
https://www.coingecko.com/en/coins/stader
https://www.coingecko.com/en/coins/lido-dao
https://www.coingecko.com/en/coins/rocket-pool
https://defillama.com/protocol/lido?mcap=true&fdv=true
https://defillama.com/protocol/rocket-pool?mcap=true&tokenLiquidity=false&fdv=true&denomination=ETH&usdInflows=false&tokenPrice=false
https://defillama.com/protocol/stader?mcap=true&fdv=true&denomination=ETH
https://defillama.com/protocol/ether.fi
https://defillama.com/protocol/frax?mcap=true
https://defillama.com/protocol/aave?mcap=true&tvl=true&fdv=true
https://defillama.com/protocol/compound-finance?mcap=true&tvl=true&fdv=true
https://www.coingecko.com/en/coins/rocket-pool
https://www.coingecko.com/en/coins/stader
https://duckduckgo.com/?q=1000000000000000000000000000%2F10%5E18&t=brave&ia=calculator
https://excalidraw.com/
https://dune.com/hildobby/eth2-staking
https://twitter.com/defense_audits/status/1763548799920685135
https://twitter.com/notifications
https://twitter.com/TrustlessState/status/1763989153656508530
https://duckduckgo.com/?q=stader+collateral+requirements&t=brave&ia=web
https://staderlabs.gitbook.io/ethereum/launch-incentives/ethx-node-operators/ethx-boosted-commission
https://staderlabs.gitbook.io/ethereum/node-operator/permissionless-node-operator/ethx-rewards-for-permissionless-node-operators/claim-el-and-sd-rewards
https://staderlabs.gitbook.io/ethereum/connect-with-us
https://discord.com/invite/qxhKa9985H
https://www.staderlabs.com/docs-v1/Ethereum/Node-operator/
https://www.staderlabs.com/docs-v1/Ethereum/Node-operator/permissionless-node-operator/ethx-rewards-for-permissionless-node-operators/sd-rewards#what-is-sd-collateral
https://dune.com/browse/dashboards?q=stader%20sd
https://dune.com/bumpytale/stader-dashboard
https://dune.com/stader_labs/ethx-general-metrics
https://dune.com/stader_labs
https://dune.com/stader_labs/sd-details
https://dune.com/stader_labs/node-operator-dashboard
https://dune.com/stader_labs/stader-revenue
https://dune.com/randomdeveloper365247/ethx-metrics
https://duckduckgo.com/?q=2%2C710%2C581%2F37%2C652%2C645&t=brave&ia=calculator
https://duckduckgo.com/?q=165%2C509%2C314%2F(655*10%5E6)&t=brave&ia=calculator
https://duckduckgo.com/?q=37%2F200&t=brave&ia=calculator
https://dune.com/browse/dashboards?q=eth+staking+dashboard
https://dune.com/anacoding/stakingapr
https://dune.com/bumpytale/stader-dashboard
https://dune.com/mjlinkraken/eth-20-staking-high-level-overview
https://dune.com/divastaking/tvl
https://dune.com/drworm/rocketpool
https://dune.com/web3academypro/rocketpool-tokenomics
https://dune.com/rp_community/rocketpool
https://dune.com/KIV/Rocketpool
https://dune.com/brandyn/rocketpool-financial-statements
https://dune.com/satoshi87012/ratio-of-rocketpool-rpl-and-reth-token-prices
https://duckduckgo.com/?q=stader+launches+ethx&t=brave&ia=web
https://www.staderlabs.com/blogs/ethereum/staders-ethx-now-live-on-mainnet/
