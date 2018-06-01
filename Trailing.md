<img src="https://github.com/ptstratx/ptstratx/blob/master/images/TrailingWiki.png" align="right" height="150" width="350">

To understand the trailing feature, please read the [section](https://wiki.profittrailer.com/doku.php?id=a_trailing_story) in the Profit Trailer wiki.

## Attention:

The historical data TradingView provides to the script, is limited. Though we have implemented the same logic for trailing as in Profit Trailer, the results cannot be that accorate.
To give you an example, if you choose a 1h chart period in TV, the script only get *1* OHLC candle, which consists of a maximum of 4 different price data points for that one hour. In opposite, PT gets several price updates (ticks) per minute, so in the one hour timeframe, PT can use more than 60 price points.

Therefore, we recommend to choose a 1min, 3min or maximum 5min chart period in TradingView, so that the script can evaluate as much data points as possible.

***
Next: [Indicator Parameters](https://github.com/ptstratx/ptstratx/wiki/Indikator-Parameter)