# Triangle-arbitrage


Find the arbitrage opportunities of trading coin B using A v.s. trading coin B using USD. 

### Assumptions: 
1. Pair(s) of coins which can be traded into both each other and USD.
2. The USD values of coin A, coin B and trading rate between A and B are highly related, e.g. the price of buying coin B using USD ~= the price of buying coin A and then trade into coin B

	
### Profitable example: 

If we buy coin A using USD, then using the coin A to trade into coin B, and in the end we sell coin B 



### Strategy Note
* round down 

As the minimal trading quantities that can be traded are different. When calculated the trading quantities using the rounding down method for more conservative purpose. 

* head(1) 

For all the pairs we found can be traded (profit positive), we will choose the most profitable one to trade. 

* Slippery point handling

In order to avoid slippery point at this moment, we also check the available trading quantities in each trading pair. If the trading quantities value is smaller then 10 time the trading base amount, orders will not be created. 

* Order type:

Currently using GTC for all limit order. As a results, the orders might not be filled 100% immediately. Please make sure you have sufficient balance left in the coins A that will be used to buy coin B during the trading. 
