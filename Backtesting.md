<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BacktestWiki_1.png" align="right" height="250" width="350">

The backtest period is the period in which PTStratX tests and calculates the strategy.

Depending on the version, 7 - 14 days (in 1 Minute Chart) can be tested on Tradingview. The larger the resolution of Candles 3m, 5m, 30, 1h, 1d are set, the further the historical period will be displayed.

Due to the fact that the strategy tester of Tradingview only buys integer coins, we recommend that you set the ratio between Initial Capital and Order Size so that you buy at least 1000 contracts at the Initial Buy, so that the error at the first DCA level is a maximum of 0.1%.
On the other hand, you shouldn't buy too many contracts, because Tradingview has problems with large numbers, I think it was 10^12 or 10^15 contracts (integer overflow).

***
Next: [Plotting](https://github.com/ptstratx/ptstratx/wiki/Plotting)