<img src="https://github.com/ptstratx/ptstratx/blob/master/images/PlottingWiki_1.png" align="right" height="450" width="350">

The script offers a couple of settings to show you when indicators trigger signals, buy/dca/sell would be triggered etc.

### Show Setting Debug Mode with letters; DCA=orange, Buy=green
If the checkbox at `Show Setting Debug Mode with Letters` is checked, the individual Buy/DCA strategies are shown in the chart as letters if they are true. However, each individual checkboxes must also be set e.g. `Show Buystrat A` for Buy Strategy A.

The green letters represent the buy indicators and the orange letters the DCA buy indicators.

### Show Buystrat ALL, Show DCA Buystrat ALL and Show SellStrat ALL
`Show Buystrat ALL`, `Show DCA Buystrat ALL` and `Show SellStrat ALL` are independent of `Show Setting Debug Mode with Letters`. If enabled, they show the candle when all Buy-/DCA-/SellStrats are true by displaying a vertical bar. Buy is displayed as green, DCA as orange and Sell as red bar.
The visualization doesn not honor an active SOM mode.

### Show Trailing Debug Information
`Show Trailing Debug Information` shows additional information about the trailing feature, such as the trailing start price.

### Additional plots
The SOM triggers are shown in the chart as letters if SOM is currently active: 
* The min/max_change trigger is visualized by an `M`.
* The dca_min/max_change trigger by an `MD`.
* The drop trigger by a `D`.
* The noise trigger by an `R`.

The letters for the (DCA-) max_change trigger and the rise trigger are shown above the candles, for the (DCA-) min_change trigger, as well as for the drop trigger below the candles.

### Input Validation

Right now, we validate the buy values and buy limit values according to the ProfitTrailer wiki. If they mismatch or don't make sense, you will be notified by a text information in the chart.

***
Next: [Oscillator Addon](https://github.com/ptstratx/ptstratx/wiki/PTStratX-Oscillator-Addon)