# indicators.json
This file handles the majority of your buy conditions. It consists of 2 parts, "indicators" and "conditions"

Documentation on all the possible indicators can be found here: [ Indicator Documentation](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Indicators)

## indicators:
in the indicators section you declare any indicators you would like to use in conditions. there are 2 mandatory fields and 1 optional field.
* "time_periods" : this represents how many candles the indicator is calculated over, this must be wrapped in square brackets and if you would like multiple time periods simply separate them with commas.  To use these values in the condition group below you just add the time period after the indicator name as demonstrated: MFI24 is the 24 candle money flow index.

* "lookback" : this field indicates how many candles to look back for crossover and reversion strategies.  If you don't require a different value simply leave it as 1

* "gain" : this value is optional and is mainly only used for moving averages but you're free to use it wherever you see fit.  "gain" scales the moving average to be used in the condition groups below.  Example: a gain of 0.995 multiplies the moving average by 0.995 so if you do price < EMA it will return true if the price is 0.5% below the EMA line. (this will be changed in the future to something that's more straight forward) 

***

    "indicators": {
        "MFI": {
            "time_periods": [24, 12],
            "lookback": 1
        },
        "CCI": {
            "lookback": 1,
            "time_periods": [14, 20]
        },
        "CDLHAMMER": {
            "lookback": 1,
            "time_periods": [0]
        },
        "CDLMORNINGSTAR": {
            "lookback": 1,
            "time_periods": [0]
        },
        "CDLMORNINGDOJISTAR": {
            "lookback": 1,
            "time_periods": [0]
        },
        "CMO": {
            "lookback": 1,
            "time_periods": [9]
        },
        "EMA": {
            "lookback": 1,
            "time_periods": [7, 14, 3],
            "gain": 0.995
        }

    },

## "conditions"
There are 3 types of conditions currently available
* simple greater than or less than, denoted as `[indicator][timeperiod] < [value] `


Example: `MFI24 < 35`

note: price can be used in the conditionals, such as in `EMA14 < price`


* CHANGE; generally used for things like RSI reversions, this is denoted as [indicator][timeperiod]CHANGE > [value]


example: `RSI14CHANGE > 5`, this indicates that the RSI14 has increased by 5 or more between the current candle and the lookback period
Another common use for this would be TEMA7CHANGE > 0 meaning the triple exponential moving average is increasing.
* cross_up or cross_down : example `EMA7 cross_up EMA14`

condition groups must each be wrapped in square brackets [] and comma separated, each condition inside must be wrapped in quotes and comma separated.

the names of the groups don't matter, I used 1,2,3,4 for readability but you can name them as you like

***


    "conditions": {
        "1": [
            "MFI24 < 35",
            "MFI12 < 25",
            "CMO9 < -15",
            "CCI20 < -90",
            "CCI14 < -100"
        ],
        "2": [
            "CDLMORNINGSTAR > 0"
        ],
        "3": [
            "CDLMORNINGDOJISTAR > 0"
        ]
    }

## Candle Patterns
for candle patterns you input it like a simple greater than or less than.
Some patterns have standard and inverted, like the hammer pattern below.

`CDLHAMMER > 0 ` returns true for the standard hammer pattern

`CDLHAMMER < 0` returns true for the inverted hammer pattern

Note: for CDLpatterns use a time period of 0 and do not add the time period at the end of the indicator name.


# Config.ini

buy_value: this is the amount in the base asset (eth/btc) to buy

trailing_value_buy: how long the bot will trail, 0.001 is equal to 0.1%

interval = Candle length in minutes, any round number greater than 1

candle_history_time = "7 days ago UTC" (you only need to change this is you want to use longer candle intervals,  such as multiple day moving averages)

max_pairs = max number of pairs to trade (BNB is included so you'll want to add 1 to whatever number you want)

min_24h_change = the lowest a coin can drop over 24h and still buy (-10 means don't buy if its dropped more than 10% in a day)

max_24h_change = maximum 24h change (10 means don't buy if somethings up 10% today)

max_1h_base_change = max percent change on base asset, 1 hour

max_24h_base_change = max percent change on base asset, 24 hour

Currently only works on the same machine as PT, this info is used to reset the DCA counter in Profit Trailer

pt_port = 8081

pt_license = profittrailer_license_here