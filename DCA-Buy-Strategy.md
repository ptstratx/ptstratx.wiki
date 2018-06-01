<br/>Up to 3 indicators with freely adjustable value and limit value values ​​can be used in one buy strategy.


<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCAWiki_new.png" align="right" height="600" width="350">
<img src="https://github.com/ptstratx/ptstratx/blob/master/images/DCA_AndersonWiki.png" align="right" height="600" width="350">

<br/>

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
* ANDERSON

If "--" is selected as a strategy, the respective strategy is ignored.

Anderson values ​​are always active and are used to calculate DCa levels as in PT2. Only if Anderson is selected as a single indicator does it have a unique selling proposition.

fields:
* Default_DCA_buy_Value sets the value of the selected indicator on which to trigger, e.g. EMAGAIN -0.5.

* Default_DCA_buy_Value_Limit limits the range of the indicator, for example:

  EMAGAIN -0.5 / -1.5 is only true if the gain is in the range of -0.5 - -1.5. Below or above this is the indicator False.

**Please note:**
With ProfitTrailer, only certain periods specified by the respective stock exchange are possible.
Even with Tradingview only certain predefined periods are possible.

<br/>

***
