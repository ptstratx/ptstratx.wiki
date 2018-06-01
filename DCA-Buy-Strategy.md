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

If "--" is choosen as an indictator, the respective strategy is ignored.

<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCA_AndersonWiki.png" align="right" height="400" width="350">


The _Anderson_ strategy is automatically used, when DCA is used and any Indicator selected. If you want to use Anderson only, without any further Indicator, just select Anderson a the only strategy. If you use any other Indicator, there is no need to additionally select Anderon.

**Fields:**
* DEFAULT_DCA_buy_Value sets the value for the selected indicator when it triggers, e.g. EMAGAIN -0.5.
* DEFAULT_DCA_buy_Value_Limit limits the range of the indicator, for example:

EMAGAIN -0.5 / -1.5 is only true if the gain is in the range of -0.5 - -1.5. Below or above the indicator is false.

For a more detailed explanation of possible buy and buy limit values, please see the [Profit Trailer wiki](https://wiki.profittrailer.com/doku.php?id=buy_and_sell_strategies)

* DEFAULT_DCA_max_buy_times
* DEFAULT_DCA_ignore_sell_only_mode
* DEFAULT_DCA_buy_trigger
* DEFAULT_DCA_buy_trigger1-9
* DEFAULT_DCA_buy_percentage
* DEFAULT_DCA_buy_percentage1-9

For further explanation of the Anderson parameters, please see the [Profit Trailer wiki](https://wiki.profittrailer.com/doku.php?id=dca_buying)


**Please note:**
* When using DEFAULT_DCA_buy_percentage parameters other than 100%, please see the comments on the TradingView Strategy Tester.
* The OBV indicator is not yet available, as the implementation in PT2 doesnot match the common OBV values of TV
* The StochRSI in PT2 is a different implementation than what you usually use in TV. We tried to match as much as possible with the PT2 values.
* With PT2, only certain time periods (specified by the respective stock exchange) are available (e.g. 5m, 15m, 1h). Please make sure to set your chart period / indicator period accordingly (more in the Indicator section.

***
Next: [Sell Strategy](https://github.com/ptstratx/ptstratx/wiki/Sell-Strategy)