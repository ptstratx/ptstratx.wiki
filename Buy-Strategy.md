<img src="https://github.com/ptstratx/ptstratx/blob/master/images/BuyWiki.png" align="right" height="500" width="350">

You can combine up to 5 indicators with freely adjustable buy and buy limit value for you buy strategy.

The following indicators are available:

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

**Fields:**
* DEFAULT_buy_Value sets the value for the selected indicator when it triggers, e.g. EMAGAIN -0.5.
* DEFAULT_buy_Value_Limit limits the range of the indicator, for example:

**For example:**
* EMAGAIN -0.5 / -1.5 is only true if the gain is in the range of -0.5 - -1.5. Below or above the indicator is false.

For a more detailed explanation of possible buy and buy limit values, please see the [Profit Trailer wiki](https://wiki.profittrailer.com/doku.php?id=buy_and_sell_strategies)


**Please note:**
* The OBV indicator is not yet available, as the implementation in PT2 does not match the common OBV values of TV
* The StochRSI in PT2 is a different implementation than what you usually use in TV. We tried to match the values with PT2 as much as possible. Right now, we do not recommend to use it, we are in touch with the PT team for further clarification.
* With PT2, only certain time periods (specified by the respective stock exchange) are available (e.g. 5m, 15m, 1h). Please make sure to set your chart period/indicator period accordingly (more in the [Indicator](https://github.com/ptstratx/ptstratx/wiki/Indikator-Parameter) section.

***

Next: [DCA Buy Strategy](https://github.com/ptstratx/ptstratx/wiki/DCA-Buy-Strategy)