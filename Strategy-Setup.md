![](https://i.imgur.com/N30r9Sf.png)
![](https://i.imgur.com/HuD3rCW.png)
![](https://i.imgur.com/54cnkLP.png)
![](https://i.imgur.com/AhTvjUW.png)
![](https://i.imgur.com/nF6U1ji.png)
![](https://i.imgur.com/k8K9XZk.png)
![](https://i.imgur.com/kV8gaDV.png)


Documentation on all the possible indicators can be found here: [ Indicator Documentation](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Indicator-Documentation)

## indicators(WIP):
in the indicators section you declare any indicators you would like to use in conditions. Every indicator has a preset time period (these are not listed yet) or you can set the time period by declaring it after the indicator as `_N` after the indicator.
A default EMA would be declared as: 
`indicators = EMA`
for a 24 period EMA you would input:
`indicators = EMA_24`
to use declare multiple indicators simply make a comma separated list
24 period EMA, and a 12 period RSI would be 
`indicators = EMA_24, RSI_12`

* "time_periods" : this represents how many candles the indicator is calculated over, this must be wrapped in square brackets and if you would like multiple time periods simply separate them with commas.  To use these values in the condition group below you just add the time period after the indicator name as demonstrated: MFI_24 is the 24 candle money flow index.

* "lookback" : this field indicates how many candles to look back for crossover and reversion strategies.  If you don't require a different value simply leave it as 1

Lookback is set on an indicator in its declaration as:
`indicators = EMA_24_LOOKBACK_3, EMA_12_LOOKBACK_3`
this would use the value from 3 candles ago to calculate EMA_24_CHANGE or the starting points on a cross condition, this is evaluated as:
EMA_24 cross_up EMA_12

`x = EMA_24`

`y = EMA_12`

`x - y > 0 and x3 - y3 < 0`

## "conditions"
There are 3 types of conditions currently available
* simple greater than or less than, denoted as `[indicator]_[timeperiod] < [value] `


Example: `MFI_24 < 35`

note: price can be used in the conditionals, such as in `EMA_14 < price`


* CHANGE; generally used for things like RSI reversions, this is denoted as [indicator][timeperiod]CHANGE > [value]


example: `RSI_14_CHANGE > 5`, this indicates that the RSI_14 has increased by 5 or more between the current candle and the lookback period
Another common use for this would be TEMA_7_CHANGE > 0 meaning the triple exponential moving average is increasing.
* cross_up or cross_down : example `EMA_7 cross_up EMA_14`



## Candle Patterns
for candle patterns you input it like a simple greater than or less than.
Some patterns have standard and inverted, like the hammer pattern below.

`CDLHARAMI > 0 ` returns true for the standard(bullish) HARAMI pattern

`CDLHARAMI < 0` returns true for the inverted(bearish) HARAMI pattern

![](http://www.onlinetradingconcepts.com/images/candlesticks/HaramiNQuptrend.gif)

[source](http://www.onlinetradingconcepts.com/TechnicalAnalysis/Candlesticks/Harami.html)

Note: for CDLpatterns use a time period of 0 and do not add the time period at the end of the indicator name.
