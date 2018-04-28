
<img src="https://github.com/ptstratx/ptstratx/blob/master/images/SellWiki.JPG" align="right" height="300" width="350">

Up to 3 indicators with freely adjustable value and limit value values ​​can be used in one buy strategy.

* EMAGAIN
* EMASPREAD
* SMAGAIN
* SMASPREAD
* SMACROSS
* EMACROSS
* HIGHBB
* LOWBB
* RSI
* STOCHRSI
* MACD

If "--" is selected as a strategy, the respective strategy is ignored.

fields:
* ALL_buy_Value sets the value of the selected indicator on which to trigger, e.g. EMAGAIN -0.5.

* ALL_Buy_Value_Limit limits the range of the indicator, for example:

  EMAGAIN -0.5 / -1.5 is only true if the gain is in the range of -0.5 - -1.5. Below or above this is the indicator False.

* Period_Buy indicates by which period the
Indicator is calculated. EMAGAIN 1h, LOWBB 15min, RSI 1 Week etc.

**Please note:**
With ProfitTrailer, only certain periods specified by the respective stock exchange are possible.
Even with Tradingview only certain predefined periods are possible.

<br/>

***
