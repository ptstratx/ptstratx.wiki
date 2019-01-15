## v1.0.9

### Added:
- STOCHRSID, STOCHRSIK and STOCHRSICROSS, but not as accurate as our other indicators, we will work on that in the in the following updates
- DCA Sell Value for GAIN Strategy
- DCA_trailing_profit
- value_limit for Sell strategies
- trailing_profit_type and DCA_trailing_profit_type implemented
### Changed:
- code optimizations to reduce compilation time
- set default paramGainSource to close

***

## v1.0.8

### Added:
- SOM_DCA_buy_trigger
- GAIN/LOWBB/HIGHBB/EMAGAIN/SMAGAIN is triggered based on configurable prices (open, high, low, close)
### Changed:
- StopLoss is triggered based on the low price (not close of a candle)

***

## v1.0.7

### Added:
- DEFAULT_DCA_ENABLED
### Fixed:
- DEFAULT_DCA_ignore_sell_only_mode does not ignore the DCA_Rebuy timeout any more

***

## v1.0.6

### Added:
- DCA_percentage
- LOSS in DCA Buy strategies
- DCA Trigger can be disabled by setting it to 0
- DEFAULT_DCA_ignore_sell_only_mode
- Default Parameter for all DCA_buy_trigger and DCA_buy_percentage in case there is no specific value per DCA step
- Max DCA trigger increased to 60, with up to DCA9 specific parameters, after that the default parameters are used
### Changed:
- STOCH indicator: Implementation for different candle periods improved to better match PT2
- Initial Capital set to 100 and Order Size to 1% as default settings
### Fixed:
- DCA Anderson is deactivated when ALL DCA trigger 1 to 5 are deactivated (before, only dcaBuy 1-3 were necessary)
- EMA/SMACROSS cross candles refer to the set ema/sma period and not the main chart period

***

## v1.0.5

### Added:
- rebuy_timeout and DCA_rebuy_timeout
- Drop/Rise-Recover Trigger
- DEFAULT_buy_min/max_change_percentage
- Stoch Indicator, but not as accurate as our other indicators, we will work on that in the in the following updates
  (it is as accurate as the many other backtesting scripts)
- Plotting the average buy price (yellow line)
- Showing the current profit of the open position (last figure in the data window)
### Changed:
- StochRSI indicator: Reimplemented calculation for different time periods for better comparison to PT2
  (Differences still exist between PT and PTStratX, we are in contact with the PT Team to further investigate)
- Indicator Periods can be choosen from a dropdown now
- Minor cosmetic changes in plots and input
- Range for backtesting allows further customization (minutes and hours added)

***

## v1.0.4

### Added:
- Debugging plots for trailing
### Changed:
- Fixed and optimized trailing (buy, dca, sell)
- Minor cosmetic changes in plots and input
###Fixed:
- StochRSI sell/buy reversed signal

***

## v1.0.3

### Added:
- Additional Script in TradingView to plot RSI, MACD, StochRSI in a separate window
### Changed:
- MACD indicator: reimplemented calculation for different time periods for better comparison to PT2
- RSI indicator: reimplemented calculation for different time periods for better comparison to PT2
- StochRSI: Implemented formula according to PT2 (attention: this differs from the commonly known StochRSI on TV and is not comparable)
- Debug & Plotting settings: some adjustments & consolidations

***

## v1.0.2
### Added:
- BBWIDTH strategy
### Changed:
- Restricted time period settings per indicator, no longer per strategy (as per PT2)
- Price Trailing according to PT2 wiki
- Backtest range starts 01.01.2017
- DCA Anderson activated automatically for all strategies
-Improved plotting of indicators
### Fixed:
- DCA max_limit = 0 goes through all triggers
- Fixed inverted emaspread signals

***

## v1.0.1
### Added:
- 3rd sell indicator
- Loss Buy-Strategy (was accidentally removed)
- Several more sell strategies
- Basic input errors will be shown (like wrong limit settings)
### Changed:
- Cleaned up settings dialog a little bit
### Fixed:
- buy_value_limit = 0 means really no limit

***

## v1.0.0
Initial release :-)