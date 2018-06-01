<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCAWiki_new.png" align="right" height="400" width="350">

You can combine up to 5 indicators with freely adjustable buy and buy limit values for you DCA buy strategy.

The following indicators are available:

* ANDERSON
* EMAGAIN
* EMASPREAD
* SMAGAIN
* SMASPREAD
* SMACROSS
* EMACROSS
* HIGHBB
* LOWBB
* BBWIDTH
* RSI
* STOCHRSI
* STOCH
* MACD
* LOSS

If "--" is chosen as an indicator, the respective strategy is ignored.

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCA_AndersonWiki.png" align="right" height="400" width="350">


The _Anderson_ strategy is automatically used when DCA is used and any Indicator selected. If you want to use Anderson only, without any further Indicator, just select Anderson a the only strategy. If you use any other Indicator, there is no need to additionally select Anderon.

**Fields:**
* DEFAULT_DCA_buy_Value sets the value for the selected indicator when it triggers, e.g. EMAGAIN -0.5.
* DEFAULT_DCA_buy_Value_Limit limits the range of the indicator, for example:

* DEFAULT_DCA_max_buy_times set the amount of triggers. 0 disables DCA
* DEFAULT_DCA_ignore_sell_only_mode still allows DCA buys, although SOM is triggered
* DEFAULT_DCA_buy_trigger is the default trigger value (e.g. if the individual DEFAULT_DCA_buy_trigger1-9 is set to 0 or if DEFAULT_DCA_max_buy_times > 9, for triggers > 9, this value is used)
* DEFAULT_DCA_buy_trigger1-9 is the individual trigger value per step
* DEFAULT_DCA_buy_percentage customises the percentage of coins to purchase when making a DCA buy in relation to overall coins owned. Usually 100 for 100%.
* DEFAULT_DCA_buy_percentage1-9 set the individual percentage value per trigger step.

**For Example:**

EMAGAIN -0.5 / -1.5 is only true if the gain is in the range of -0.5 - -1.5. Below or above the indicator is false.

For further explanation, see the Profit Trailer wiki:
* [Buy and Sell Strategies](https://wiki.profittrailer.com/doku.php?id=buy_and_sell_strategies)
* [Anderson / DCA Buying](https://wiki.profittrailer.com/doku.php?id=dca_buying)


**Please note:**
* When using DEFAULT_DCA_buy_percentage parameters other than 100%, please see the comments on the TradingView Strategy Tester.
* The OBV indicator is not yet available, as the implementation in PT2 does not match the common OBV values of TV
* The StochRSI in PT2 is a different implementation than what you usually use in TV. We tried to match the values with PT2 as much as possible. Right now, we do not recommend to use it, we are in touch with the PT team for further clarification.
* With PT2, only certain time periods (specified by the respective stock exchange) are available (e.g. 5m, 15m, 1h). Please make sure to set your chart period/indicator period accordingly (more in the Indicator section.

***
Next: [Sell Strategy](https://github.com/ptstratx/ptstratx/wiki/Sell-Strategy)