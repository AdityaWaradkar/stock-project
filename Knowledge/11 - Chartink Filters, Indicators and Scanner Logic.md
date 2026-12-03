## 11.1 Stock Attributes, Indicators and Constants

When creating a scanner in Chartink, you'll work with three fundamental building blocks.

### A. Stock Attributes

Stock attributes represent market-data values associated with an instrument.

Examples:

|Attribute|Meaning|
|---|---|
|Open|Opening price|
|High|Highest price|
|Low|Lowest price|
|Close|Closing price|
|Volume|Traded quantity|
|LTP|Last Traded Price|

For example:

```
Latest Close > 500
```

This condition identifies stocks whose latest closing price is above ₹500.

### B. Technical Indicators

Technical indicators are mathematical calculations performed on market data.

Common indicators available in screening platforms include:

|Indicator|Purpose|
|---|---|
|SMA|Simple Moving Average|
|EMA|Exponential Moving Average|
|RSI|Relative Strength Index|
|MACD|Trend and momentum analysis|
|ADX|Trend strength|
|ATR|Volatility measurement|
|Bollinger Bands|Price volatility and relative price levels|
|Stochastic|Momentum analysis|

Example:

```
Latest RSI(14) > 60
```

This identifies stocks with a 14-period RSI greater than 60.

Another example:

```
Latest Close > Latest SMA(Close, 50)
```

This identifies stocks trading above their 50-period simple moving average.

### C. Constants

Constants are fixed values used in screening conditions.

Examples:

```
Close > 100
RSI(14) > 70
Volume > 100000
```

Here, `100`, `70` and `100000` are constants.

### Understanding the Difference

|Component|Example|Type|
|---|---|---|
|Close|1,500|Stock attribute|
|RSI(14)|65|Technical indicator|
|100|100|Constant|
|SMA(Close, 50)|1,450|Technical indicator|

A screening condition generally compares attributes or indicator values against constants or other calculated values.

---

## 11.2 Offsets and Historical Comparisons

An offset specifies which candle's data should be used when evaluating a condition.

This allows you to compare current market values with previous market values.

### A. Understanding Offsets

Consider the following daily closing prices:

|Trading Day|Closing Price|
|---|--:|
|Monday|₹100|
|Tuesday|₹105|
|Wednesday|₹110|
|Thursday|₹108|
|Friday|₹115|

If today is Friday:

|Chartink Offset|Meaning|Value|
|---|---|--:|
|Latest|Current candle|₹115|
|1 day ago|Previous candle|₹108|
|2 days ago|Two candles ago|₹110|
|3 days ago|Three candles ago|₹105|

For example:

```
Latest Close > 1 day ago Close
```

This identifies stocks whose latest closing price is higher than their previous trading day's closing price.

### B. Why Are Offsets Useful?

Suppose you want to identify stocks whose RSI has increased compared with yesterday.

Your condition:

```
Latest RSI(14) > 1 day ago RSI(14)
```

Or stocks whose current volume is higher than yesterday:

```
Latest Volume > 1 day ago Volume
```

You can also compare current prices against historical highs and lows.

### C. Intraday Offsets

Chartink also supports accessing individual intraday candles.

For example, on a 5-minute timeframe:

|Offset|Meaning|
|---|---|
|`[0]`|Latest 5-minute candle|
|`[=1]`|First 5-minute candle of the current trading day|
|`[=3]`|Third 5-minute candle of the current trading day|
|`[-1]`|Previous trading day's last 5-minute candle|

This is useful when constructing intraday scanners.

**Important:** Chartink distinguishes between historical candle offsets and specific intraday candle positions. Make sure you select the correct offset type.

Reference: [Chartink — Intraday Candle Offsets](https://chartink.com/articles/scanner/filter-stocks-using-1st-2nd-or-any-candle-in-our-scanner/?utm_source=chatgpt.com)

---

## 11.3 AND, OR and Grouped Conditions

We previously covered Boolean operators. Now let's understand how Chartink implements them.

### A. AND Conditions

All conditions must be satisfied.

Example:

```
Close > 100
AND
RSI(14) > 60
AND
Volume > 100000
```

A stock qualifies only when all three conditions are TRUE.

### B. OR Conditions

At least one condition must be satisfied.

Example:

```
RSI(14) > 70
OR
RSI(14) < 30
```

This identifies stocks with either overbought or oversold RSI readings.

### C. Grouped Conditions

Sometimes you need more complex logic.

Consider this requirement:

- Stock price must be above ₹100.
- AND either:
    - RSI must be above 70.
    - OR MACD must be bullish.

The logical expression becomes:

```
Close > 100

AND

(
    RSI(14) > 70
    OR
    MACD Line > MACD Signal
)
```

In Chartink, this can be implemented using sub-filters or grouped filters.

### D. Understanding Nested Logic

Consider another example:

```
(
    RSI(14) > 70
    AND
    Volume > 100000
)

OR

(
    RSI(14) < 30
    AND
    Volume > 200000
)
```

This identifies:

- Stocks with high RSI and sufficient volume.
- OR stocks with low RSI and even higher volume.

Grouping is important because it controls how conditions are evaluated together.

### Developer Perspective

Think of grouped filters as nested Boolean expressions.

For example, in Python:

```
condition = (
    (rsi > 70 and volume > 100000)
    or
    (rsi < 30 and volume > 200000)
)
```

This is conceptually equivalent to the screening logic above.

---

## 11.4 Crossovers, Arithmetic Operations and Custom Indicators

This section covers some of Chartink's more powerful capabilities.

### A. Crossover Conditions

A crossover occurs when one value moves from one side of another value to the opposite side.

There are two common types.

**Bullish Crossover:**

An indicator crosses above another indicator.

Example:

```
EMA(20) Crossed above EMA(50)
```

This means:

- Previously, EMA(20) was below EMA(50).
- Currently, EMA(20) is above EMA(50).

**Bearish Crossover:**

An indicator crosses below another indicator.

Example:

```
EMA(20) Crossed below EMA(50)
```

This means:

- Previously, EMA(20) was above EMA(50).
- Currently, EMA(20) is below EMA(50).

A crossover is different from simply checking whether one indicator is currently above another.

For example:

```
EMA(20) > EMA(50)
```

Checks the current relationship.

Whereas:

```
EMA(20) Crossed above EMA(50)
```

Checks whether the relationship changed from below to above.

### B. Arithmetic Operations

Chartink allows mathematical operations between filter components.

Common operations:

|Operator|Operation|
|---|---|
|`+`|Addition|
|`-`|Subtraction|
|`*`|Multiplication|
|`/`|Division|

Example:

Suppose yesterday's closing price was ₹100.

You want to identify stocks opening more than 3% higher.

Condition:

```
Latest Open > 1 day ago Close * 1.03
```

If yesterday's closing price was ₹100:

₹100 × 1.03 = ₹103.

The stock qualifies if today's opening price is greater than ₹103.

Another example:

Identify stocks whose closing price has increased by more than 5% compared with yesterday.

```
Latest Close > 1 day ago Close * 1.05
```

### C. Functional Filters: MIN and MAX

Chartink provides functional filters that calculate minimum and maximum values over a specified period.

**MAX**

Finds the highest value over a specified number of periods.

Example:

```
Latest High >= Max(252, High)
```

Conceptually, this identifies stocks trading at their 252-period high.

**MIN**

Finds the lowest value over a specified number of periods.

Example:

```
Latest Low <= Min(252, Low)
```

This identifies stocks trading at their 252-period low.

These functions are useful for:

- 52-week high scans.
- 52-week low scans.
- Breakout detection.
- Historical price comparisons.

### D. Custom Indicators

Custom indicators allow you to define your own mathematical formulas using existing attributes and indicators.

For example, consider the HLC3 indicator.

HLC3 represents the average of High, Low and Close.

Formula:

```
HLC3 = (High + Low + Close) / 3
```

You can define this as a custom indicator and reuse it in different scanners.

Another example:

```
Price Momentum = Close - 10 days ago Close
```

You can use this calculated value in screening conditions.

Think of custom indicators as reusable calculated variables.

**Developer perspective:** Custom indicators are similar to reusable functions or computed fields in software applications.

Reference: [Chartink — Custom Indicators](https://chartink.com/articles/scanner/now-create-your-own-custom-indicators/?utm_source=chatgpt.com)

---

## Developer Perspective: Mapping Chartink to Programming

You should now be able to translate screening logic into programming concepts.

|Chartink Concept|Programming Equivalent|
|---|---|
|Stock Attributes|Data fields|
|Technical Indicators|Functions|
|Constants|Variables / literals|
|Offsets|Array indexing / historical records|
|AND / OR|Boolean operators|
|Grouped Filters|Nested conditions|
|Crossover|State-transition detection|
|Arithmetic|Mathematical expressions|
|MIN / MAX|Aggregation functions|
|Custom Indicators|Reusable functions|

For example, this Chartink screening logic:

```
Close > 100
AND RSI(14) > 60
AND EMA(20) Crossed above EMA(50)
```

Can conceptually be represented in Python as:

```
condition = (
    close > 100
    and rsi_14 > 60
    and previous_ema_20 <= previous_ema_50
    and current_ema_20 > current_ema_50
)
```

This is a conceptual translation, not a complete production implementation. A real implementation must also handle candle completion, timestamps, missing data and indicator calculations.

**One important detail:** Crossover conditions should generally compare values calculated on compatible timeframes. Chartink also documents limitations when comparing different timeframes using its crossover operator. [Chartink](https://chartink.com/articles/scanner/stock-screener-faq/?utm_source=chatgpt.com)

---

