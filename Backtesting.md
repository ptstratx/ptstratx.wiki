## Preamble

Backtesting is a prediction model on historical data. It tries to give you an idea on how your strategy would have performed and is helpful comparing different strategies.

**Warning**

Please consider that backtesting results are **never** comparable with real results. It is a prediction based on a restricted dataset (e.g. 5min price candles in TV compared to real ticks in PT) and, as you are not part of the real order books, your trade won't participate in the real trades.

Also, what has worked in the past might not be true in the future.

That should be enough warnings. If you still have questions on backtesting, check our support groups.

## Backtesting in TradingView

In TradingView, you can see your backtesting results of your strategy in the so called _strategy tester_. It shows you the overall performance and also lists each trades and its gain.

In the chart window, you can see the corresponding long positions (buy) in blue, and dca buys as well as exits (sell) in purple.

![](https://raw.githubusercontent.com/ptstratx/ptstratx/master/images/backtesting_strategy_tester1.png)

## Settings in PTStratX

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BacktestWiki_1.png" align="right" height="250" width="350">

In the backtest settings of PTStratX, you can define the timeframe for the strategy tester of TV. E.g. you can restrict the timeframe to a certain week to test a particular market condition.

**Please note:**

Depending on your TradingView subscription, the historical data is restricted, it is either 7 day (free version) or 14 days (pro subscription) for a 1min chart. The longer the resolution is set, e.g. 3m, 5m, 30, 1h, 1d, the morehistorical data will be displayed. [More information on TV](https://www.tradingview.com/wiki/FAQ#How_much_history_is_available_on_a_chart.3F)

## Restrictions and important settings

It is important to understand the fact, that the strategy tester of TradingView only buys whole coins (e.g. 1 BTC and not 0.1BTC). Therefore, you have to set your _Initial Capital_ and _Order Size_ accordingly. You can modify these settings in the _Format_ window in the _Properties_ tab.

![](https://raw.githubusercontent.com/ptstratx/ptstratx/master/images/backtesting_strategy_tester2.png)

We recommend that you set the ratio between _Initial Capital_ and _Order Size_ to buy at least 1000 contracts with the first buy. This is also very important for subsequent DCA buys, especially when using DCA_buy_percentage values other than 100%. With more contracts, the DCA_buy_percentage calculation works better. E.g.:
* If you have 1 contract, DCA kicks in with a DCA_buy_percentage setting of 99, TV would calculate: 1 * 0.99 = 0.99, but would round it down to 0 (this is how TV works, we cannot change it). So no additional contract would be bought.
* If you have 1000 contract, DCA kicks in with again a DCA_buy_percentage setting of 99, TV would calculate: 100 * 0.99 = 99. TV is able to buy 99 additional contracts for DCA.

Some more comments and hints:
* Make sure, not to buy too many contracts initially, because Tradingview has problems with large numbers (from our experience, it is 10^12 or 10^15 contracts in total and results in an internal integer overflow of TV.
* Especially for USDT markets, we recommend increasing the _Initial Capital_.
* The _Initial Capital_ setting is not considered by TV for the DCA buys.

***
Next: [Plotting](https://github.com/ptstratx/ptstratx/wiki/Plotting)