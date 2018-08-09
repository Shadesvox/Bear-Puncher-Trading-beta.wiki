> In most cases the Name and Output are the same, but there are exceptions to this. When an indicator has multiple outputs you would simply choose what output you want to use and write that in your condition group. When adding the indicator to the indicators list in config.ini you will ALWAYS use the Name, not the Output

> Example: 

> indicators = BBANDS_14 -> LOWERBAND_14, MIDDLEBAND_14, UPPERBAND_14 (the last 3 values starting with LOWERBAND would be used in a condition)

> buy_condition_1 = LOWERBAND_14 GAIN -1


## **Function group: Pattern Recognition**  
#### General Usage: Normal: CDLPATTERN > 0  Inverted: CDLPATTERN < 0 

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Two Crows | CDL2CROWS | CDL2CROWS |
| Three Black Crows | CDL3BLACKCROWS | CDL3BLACKCROWS |
| Three Inside Up/Down | CDL3INSIDE | CDL3INSIDE |
| Three-Line Strike  | CDL3LINESTRIKE | CDL3LINESTRIKE |
| Three Outside Up/Down | CDL3OUTSIDE | CDL3OUTSIDE |
| Three Stars In The South | CDL3STARSINSOUTH | CDL3STARSINSOUTH |
| Three Advancing White Soldiers | CDL3WHITESOLDIERS | CDL3WHITESOLDIERS |
| Abandoned Baby | CDLABANDONEDBABY | CDLABANDONEDBABY |
| Advance Block | CDLADVANCEBLOCK | CDLADVANCEBLOCK |
| Belt-hold | CDLBELTHOLD | CDLBELTHOLD |
| Breakaway | CDLBREAKAWAY | CDLBREAKAWAY |
| Closing Marubozu | CDLCLOSINGMARUBOZU | CDLCLOSINGMARUBOZU |
| Concealing Baby Swallow | CDLCONCEALBABYSWALL | CDLCONCEALBABYSWALL |
| Counterattack | CDLCOUNTERATTACK | CDLCOUNTERATTACK |
| Dark Cloud Cover | CDLDARKCLOUDCOVER | CDLDARKCLOUDCOVER |
| Doji | CDLDOJI | CDLDOJI |
| Doji Star | CDLDOJISTAR | CDLDOJISTAR |
| Dragonfly Doji | CDLDRAGONFLYDOJI | CDLDRAGONFLYDOJI |
| Engulfing Pattern | CDLENGULFING | CDLENGULFING |
| Evening Doji Star | CDLEVENINGDOJISTAR | CDLEVENINGDOJISTAR |
| Evening Star | CDLEVENINGSTAR | CDLEVENINGSTAR |
| Up/Down-gap side-by-side white lines | CDLGAPSIDESIDEWHITE | CDLGAPSIDESIDEWHITE |
| Gravestone Doji | CDLGRAVESTONEDOJI | CDLGRAVESTONEDOJI |
| Hammer | CDLHAMMER | CDLHAMMER |
| Hanging Man | CDLHANGINGMAN | CDLHANGINGMAN |
| Harami Pattern | CDLHARAMI | CDLHARAMI |
| Harami Cross Pattern | CDLHARAMICROSS | CDLHARAMICROSS |
| High-Wave Candle | CDLHIGHWAVE | CDLHIGHWAVE |
| Hikkake Pattern | CDLHIKKAKE | CDLHIKKAKE |
| Modified Hikkake Pattern | CDLHIKKAKEMOD | CDLHIKKAKEMOD |
| Homing Pigeon | CDLHOMINGPIGEON | CDLHOMINGPIGEON |
| Identical Three Crows | CDLIDENTICAL3CROWS | CDLIDENTICAL3CROWS |
| In-Neck Pattern | CDLINNECK | CDLINNECK |
| Inverted Hammer | CDLINVERTEDHAMMER | CDLINVERTEDHAMMER |
| Kicking | CDLKICKING | CDLKICKING |
| Kicking - bull/bear determined by the longer marubozu | CDLKICKINGBYLENGTH | CDLKICKINGBYLENGTH |
| Ladder Bottom | CDLLADDERBOTTOM | CDLLADDERBOTTOM |
| Long Legged Doji | CDLLONGLEGGEDDOJI | CDLLONGLEGGEDDOJI |
| Long Line Candle | CDLLONGLINE | CDLLONGLINE |
| Marubozu | CDLMARUBOZU | CDLMARUBOZU |
| Matching Low | CDLMATCHINGLOW | CDLMATCHINGLOW |
| Mat Hold | CDLMATHOLD | CDLMATHOLD |
| Morning Doji Star | CDLMORNINGDOJISTAR | CDLMORNINGDOJISTAR |
| Morning Star | CDLMORNINGSTAR | CDLMORNINGSTAR |
| On-Neck Pattern | CDLONNECK | CDLONNECK |
| Piercing Pattern | CDLPIERCING | CDLPIERCING |
| Rickshaw Man | CDLRICKSHAWMAN | CDLRICKSHAWMAN |
| Rising/Falling Three Methods | CDLRISEFALL3METHODS | CDLRISEFALL3METHODS |
| Separating Lines | CDLSEPARATINGLINES | CDLSEPARATINGLINES |
| Shooting Star | CDLSHOOTINGSTAR | CDLSHOOTINGSTAR |
| Short Line Candle | CDLSHORTLINE | CDLSHORTLINE |
| Spinning Top | CDLSPINNINGTOP | CDLSPINNINGTOP |
| Stalled Pattern | CDLSTALLEDPATTERN | CDLSTALLEDPATTERN |
| Stick Sandwich | CDLSTICKSANDWICH | CDLSTICKSANDWICH |
| Takuri (Dragonfly Doji with very long lower shadow) | CDLTAKURI | CDLTAKURI |
| Tasuki Gap | CDLTASUKIGAP | CDLTASUKIGAP |
| Thrusting Pattern | CDLTHRUSTING | CDLTHRUSTING |
| Tristar Pattern | CDLTRISTAR | CDLTRISTAR |
| Unique 3 River | CDLUNIQUE3RIVER | CDLUNIQUE3RIVER |
| Upside Gap Two Crows | CDLUPSIDEGAP2CROWS | CDLUPSIDEGAP2CROWS |
| Upside/Downside Gap Three Methods | CDLXSIDEGAP3METHODS | CDLXSIDEGAP3METHODS |

## **Function group: Momentum Indicators** 
#### General usage:  (output) < (number) 

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Average Directional Movement Index | ADX | ADX |
| Average Directional Movement Index Rating | ADXR | ADXR |
| Absolute Price Oscillator | APO | APO |
| Aroon | AROON | AROONDOWN, AROONUP |
| Aroon Oscillator | AROONOSC | AROONOSC |
| Balance Of Power | BOP | BOP |
| Commodity Channel Index | CCI | CCI |
| Chande Momentum Oscillator | CMO | CMO |
| Directional Movement Index | DX | DX |
| Moving Average Convergence/Divergence | MACD | MACD, MACDSIGNAL, MACDHIST |
| MACD with controllable MA type | MACDEXT | MACD, MACDSIGNAL, MACDHIST |
| Moving Average Convergence/Divergence Fix 12/26 | MACDFIX | MACD, MACDSIGNAL, MACDHIST |
| Money Flow Index | MFI | MFI |
| Minus Directional Indicator | MINUS_DI | MINUS_DI |
| Minus Directional Movement | MINUS_DM | MINUS_DM |
| Momentum | MOM | MOM |
| Plus Directional Indicator | PLUS_DI | PLUS_DI |
| Plus Directional Movement | PLUS_DM | PLUS_DM |
| Percentage Price Oscillator | PPO | PPO |
| Rate of change : ((price/prevPrice)-1)*100 | ROC | ROC |
| Rate of change Percentage: (price-prevPrice)/prevPrice | ROCP | ROCP |
| Rate of change ratio: (price/prevPrice) | ROCR | ROCR |
| Rate of change ratio 100 scale: (price/prevPrice)*100 | ROCR100 | ROCR100 |
| Relative Strength Index | RSI | RSI |
| Stochastic | STOCH | SLOWK, SLOWD |
| Stochastic Fast | STOCHF | FASTK, FASTD |
| Stochastic Relative Strength Index | STOCHRSI | FASTK, FASTD |
| 1-day Rate-Of-Change (ROC) of a Triple Smooth EMA | TRIX | TRIX |
| Ultimate Oscillator | ULTOSC | ULTOSC |
| Williams %R | WILLR | WILLR |

## **Function group: Overlap Studies** 
#### General usage: (output) GAIN (% value)

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Bollinger Bands | BBANDS | UPPERBAND, MIDDLEBAND, LOWERBAND |
| Double Exponential Moving Average | DEMA | DEMA |
| Exponential Moving Average | EMA | EMA |
| Hilbert Transform - Instantaneous Trendline | HT_TRENDLINE | HT_TRENDLINE |
| Kaufman Adaptive Moving Average | KAMA | KAMA |
| Moving average | MA | MA |
| MESA Adaptive Moving Average | MAMA | MAMA, FAMA |
| Moving average with variable period | MAVP | MAVP |
| MidPoint over period | MIDPOINT | MIDPOINT |
| Midpoint Price over period | MIDPRICE | MIDPRICE |
| Parabolic SAR | SAR | SAR |
| Parabolic SAR - Extended | SAREXT | SAREXT |
| Simple Moving Average | SMA | SMA |
| Triple Exponential Moving Average (T3) | T3 | T3 |
| Triple Exponential Moving Average | TEMA | TEMA |
| Triangular Moving Average | TRIMA | TRIMA |
| Weighted Moving Average | WMA | WMA |
| Function group: Price Transform, |  | |
| Average Price | AVGPRICE | AVGPRICE |
| Median Price | MEDPRICE | MEDPRICE |
| Typical Price | TYPPRICE | TYPPRICE |
| Weighted Close Price | WCLPRICE | WCLPRICE |

## **Function group: Volume Indicators** 
#### General usage:  (output) < (number) 
| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Chaikin A/D Line | AD | AD |
| Chaikin A/D Oscillator | ADOSC | ADOSC |
| On Balance Volume | OBV | OBV |


## **Function group: Volatility Indicators**
#### General Usage: Varies, condition or gain

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Average True Range | ATR | ATR |
| Normalized Average True Range | NATR | NATR |
| True Range | TRANGE | TRANGE |


## **Function group: Statistic Functions**
#### General Usage: GAIN

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Pearsons Correlation Coefficient (r) | CORREL | CORREL |
| Linear Regression | LINEARREG | LINEARREG |
| Linear Regression Angle | LINEARREG_ANGLE | LINEARREG_ANGLE |
| Linear Regression Intercept | LINEARREG_INTERCEPT | LINEARREG_INTERCEPT |
| Linear Regression Slope | LINEARREG_SLOPE | LINEARREG_SLOPE |
| Standard Deviation | STDDEV | STDDEV |
| Time Series Forecast | TSF | TSF |
| Variance | VAR | VAR |



## **Function group: Math Operators** 
#### General Usage: Work in progress

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Vector Arithmetic Add | ADD | ADD |
| Vector Arithmetic Div | DIV | DIV |
| Highest value over a specified period | MAX | MAX |
| Index of highest value over a specified period | MAXINDEX | MAXINDEX |
| Lowest value over a specified period | MIN | MIN |
| Index of lowest value over a specified period | MININDEX | MININDEX |
| Lowest and highest values over a specified period | MINMAX | MIN, MAX |
| Indexes of lowest and highest values over a specified period | MINMAXINDEX | MINIDX, MAXIDX |
| Vector Arithmetic Mult | MULT | MULT |
| Vector Arithmetic Substraction | SUB | SUB |
| Summation | SUM | SUM |

## **Function group: Math Transform** 
#### General Usage: Work in progress

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Vector Trigonometric ACos | ACOS | ACOS |
| Vector Trigonometric ASin | ASIN | ASIN |
| Vector Trigonometric ATan | ATAN | ATAN |
| Vector Ceil | CEIL | CEIL |
| Vector Trigonometric Cos | COS | COS |
| Vector Trigonometric Cosh | COSH | COSH |
| Vector Arithmetic Exp | EXP | EXP |
| Vector Floor | FLOOR | FLOOR |
| Vector Log Natural | LN | LN |
| Vector Log10 | LOG10 | LOG10 |
| Vector Trigonometric Sin | SIN | SIN |
| Vector Trigonometric Sinh | SINH | SINH |
| Vector Square Root | SQRT | SQRT |
| Vector Trigonometric Tan | TAN | TAN |
| Vector Trigonometric Tanh | TANH | TANH |


## **Function group: Cycle Indicators** 
### **_Not yet usable - in active development._**

| Indicator | Name | Outputs |
| :---        |    :----:   |          ---: |
| Hilbert Transform - Dominant Cycle Period | HT_DCPERIOD | HT_DCPERIOD |
| Hilbert Transform - Dominant Cycle Phase | HT_DCPHASE | HT_DCPHASE |
| Hilbert Transform - Phasor Components | HT_PHASOR | INPHASE, QUADRATURE |
| Hilbert Transform - SineWave | HT_SINE | SINE, LEADSINE |
| Hilbert Transform - Trend vs Cycle Mode | HT_TRENDMODE | HT_TRENDMODE |

