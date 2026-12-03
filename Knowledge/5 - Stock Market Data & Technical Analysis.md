# 5.1 OHLC Data and Candlestick Charts

### What is OHLC?

OHLC stands for:

- **Open:** Price at which an instrument starts trading during a particular timeframe.
- **High:** Highest traded price during that timeframe.
- **Low:** Lowest traded price during that timeframe.
- **Close:** Last traded price during that timeframe.

Example:

Suppose Reliance has the following price movements during a trading day:

|Parameter|Price|
|---|--:|
|Open|₹1,400|
|High|₹1,450|
|Low|₹1,390|
|Close|₹1,430|

This is called OHLC data.

### What is a Candlestick Chart?

A candlestick is a visual representation of OHLC data.

Each candlestick represents price movement during a specific timeframe.

For example:

- 1-minute candlestick: Represents one minute of trading.
- 5-minute candlestick: Represents five minutes.
- Daily candlestick: Represents one trading day.
- Weekly candlestick: Represents one trading week.

A candlestick consists of two components:

**1. Body**

Represents the difference between opening and closing prices.

**2. Wick (Shadow)**

Represents the highest and lowest prices reached during the timeframe.

### Bullish and Bearish Candlesticks

**Bullish Candle:**

Closing price is higher than opening price.

**Bearish Candle:**

Closing price is lower than opening price.

![[Pasted image 20261202220336.png]]
### Example

Consider:

```
Open  = ₹100
High  = ₹120
Low   = ₹95
Close = ₹115
```

Since the closing price is higher than the opening price, this is a bullish candle.

**Developer perspective:** OHLC data is one of the most common data structures you'll encounter when working with historical market-data APIs and charting systems.

---

# 5.2 Timeframes and Historical Market Data

A timeframe determines the duration represented by a single candle.

For example, a stock's price data can be represented using different timeframes.

|Timeframe|Meaning|
|---|---|
|1 Minute|One-minute price data|
|5 Minutes|Five-minute price data|
|15 Minutes|Fifteen-minute price data|
|30 Minutes|Thirty-minute price data|
|1 Hour|One-hour price data|
|Daily|One trading day|
|Weekly|One trading week|
|Monthly|One trading month|

### Example

Suppose you're analysing Infosys using a 5-minute timeframe.

During a normal continuous trading session of 9:15 AM to 3:30 PM, there are 75 five-minute intervals.

Each interval produces one OHLC candle if trading data is available.

For a daily timeframe, the entire trading session is represented by one candle.

### What is Historical Market Data?

Historical market data contains previously recorded information about an instrument.

It may include:

- Open price.
- High price.
- Low price.
- Close price.
- Volume.
- Timestamp.

Example:

|Timestamp|Open|High|Low|Close|Volume|
|---|--:|--:|--:|--:|--:|
|09:15|100|105|99|103|10,000|
|09:20|103|108|102|107|15,000|
|09:25|107|110|104|105|12,000|

This data can be used to:

- Generate candlestick charts.
- Calculate technical indicators.
- Analyse historical price movements.
- Backtest trading strategies.
- Identify market patterns.

### What is Live Market Data?

Live market data represents current market information.

Depending on the data feed, it can contain:

- Last traded price (LTP).
- Trading volume.
- Bid and ask prices.
- OHLC values.
- Market depth.
- Timestamps.

Historical and live data are fundamental components of automated trading systems.

---

# 5.3 Technical Indicators

Technical indicators are mathematical calculations performed on price, volume or other market data.

They help traders analyse market trends, momentum and volatility.

We'll cover three commonly used indicators.

### A. Moving Average (MA)

A moving average calculates the average price over a specified number of periods.

For example, a 5-day Simple Moving Average (SMA) calculates the average closing price of the previous five trading days.

Formula:

`SMA = Sum of Closing Prices / Number of Periods`

Example:

Closing prices:

100, 110, 120, 130, 140.

5-day SMA:

(100 + 110 + 120 + 130 + 140) / 5

= ₹120.

Moving averages help identify trends and smooth out short-term price fluctuations.

Common moving averages:

- 9 SMA
- 20 SMA
- 50 SMA
- 100 SMA
- 200 SMA

### B. Relative Strength Index (RSI)

RSI is a momentum indicator that measures the speed and magnitude of recent price movements.

Its value ranges from 0 to 100.

Common interpretations:

|RSI Value|General Interpretation|
|---|---|
|Above 70|Potentially overbought|
|Below 30|Potentially oversold|
|Around 50|Neutral momentum reference|

Example:

If a stock has an RSI of 75, it may indicate strong recent upward momentum and potentially overbought conditions.

RSI should not be treated as an automatic buy or sell signal.

### C. Moving Average Convergence Divergence (MACD)

MACD is a momentum and trend-following indicator.

It consists of:

- MACD Line.
- Signal Line.
- Histogram.

The MACD line is calculated using the difference between two Exponential Moving Averages (EMAs).

Common settings:

- 12-period EMA.
- 26-period EMA.
- 9-period Signal Line.

A bullish crossover occurs when the MACD line crosses above the signal line.

A bearish crossover occurs when the MACD line crosses below the signal line.

![[Pasted image 20261202220440.png]]
### Summary

|Indicator|Primary Purpose|
|---|---|
|SMA / EMA|Trend identification|
|RSI|Momentum analysis|
|MACD|Trend and momentum analysis|

**Developer perspective:** Indicators are mathematical functions applied to market data. A stock screener evaluates these calculations against specified conditions.

For example:

`RSI(14) > 70`

This condition identifies stocks whose 14-period RSI is above 70.

---

# 5.4 Support, Resistance and Breakouts

These are basic technical analysis concepts used in stock screening and trading strategies.

### A. Support

Support is a price level or zone where buying interest has historically been strong enough to prevent or slow further price declines.

Example:

A stock repeatedly falls towards ₹500 but recovers.

₹500 may be considered a support zone.

### B. Resistance

Resistance is a price level or zone where selling pressure has historically been strong enough to prevent or slow further price increases.

Example:

A stock repeatedly rises towards ₹600 but declines.

₹600 may be considered a resistance zone.

### C. Breakout

A breakout occurs when the price moves beyond an established support or resistance level.

Example:

A stock repeatedly faces resistance around ₹600.

Eventually, its price moves above ₹600 with increased trading volume.

This may indicate a bullish breakout.

### D. Breakdown

A breakdown occurs when the price moves below an established support level.

Example:

A stock repeatedly finds support around ₹500.

Eventually, its price falls below ₹500.

This may indicate a bearish breakdown.

![[Pasted image 20261202220517.png]]

### Why Are These Concepts Important?

A stock screener can identify stocks satisfying conditions such as:

- Price crossing above the 50-day moving average.
- RSI crossing above 60.
- Price breaking its previous 20-day high.
- Volume increasing above its average.
- Price moving above a resistance level.

These are examples of screening conditions, not guaranteed trading signals.

Chartink allows users to combine such conditions to identify stocks matching their criteria.

---

# Chapter 5: Quick Revision

|Concept|Meaning|
|---|---|
|OHLC|Open, High, Low and Close|
|Candlestick|Visual representation of price movement|
|Timeframe|Duration represented by a candle|
|LTP|Last Traded Price|
|Volume|Quantity traded|
|Historical Data|Previously recorded market data|
|Live Data|Current market information|
|SMA|Simple Moving Average|
|EMA|Exponential Moving Average|
|RSI|Relative Strength Index|
|MACD|Moving Average Convergence Divergence|
|Support|Price zone where buying interest may emerge|
|Resistance|Price zone where selling pressure may emerge|
|Breakout|Price movement above resistance|
|Breakdown|Price movement below support|

---

## Developer Perspective: What You Should Take Away

At this point, you should understand that market-data systems generally work with two important categories:

**1. Raw Market Data**

- Prices.
- Volume.
- OHLC.
- Timestamps.
- Bid and ask prices.

**2. Derived Market Data**

- Moving averages.
- RSI.
- MACD.
- Support and resistance levels.
- Other calculated indicators.

A stock screener processes market data, calculates or accesses derived indicators, and evaluates conditions to identify matching instruments.

This is the foundation of technical screening.

---
