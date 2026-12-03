# 6.1 What is a Stock Screener?

A stock screener is a tool that filters stocks based on predefined conditions.

Instead of manually checking hundreds or thousands of stocks, you define conditions and let the screener identify matching stocks.

### Example

Suppose you want to identify Indian stocks satisfying these conditions:

- Stock price above ₹100.
- RSI greater than 60.
- Current volume greater than average volume.
- Stock price above its 50-day moving average.

You enter these conditions into a stock screener.

The screener evaluates the stocks in its universe and returns those satisfying the conditions.

For example:

|Stock|Price|RSI|Volume Condition|Above 50 SMA|
|---|--:|--:|---|---|
|Stock A|₹250|65|Yes|Yes|
|Stock B|₹180|45|Yes|Yes|
|Stock C|₹320|72|Yes|Yes|
|Stock D|₹90|80|Yes|Yes|

Your screener returns:

- Stock A
- Stock C

Stock B fails the RSI condition.

Stock D fails the price condition.

### What is a Stock Universe?

A stock universe is the collection of instruments that a screener evaluates.

Examples:

- NIFTY 50 stocks.
- NIFTY 500 stocks.
- All NSE-listed equity stocks.
- A custom watchlist.

The universe determines which instruments are eligible to appear in the screening results.

### Screener vs Scanner

These terms are sometimes used interchangeably, but there's a useful distinction.

|Stock Screener|Stock Scanner|
|---|---|
|Filters stocks using conditions|Identifies stocks matching conditions, often as market data changes|
|Can be used for historical or current analysis|Commonly used for real-time or periodic monitoring|
|Often used for research|Often used to identify trading opportunities|

The distinction isn't universal. Different platforms use these terms differently.

---

# 6.2 Screening Conditions, Filters and Logical Operators

This is the most important technical concept behind stock screeners.

A screener evaluates conditions against market data.

### A. Conditions

A condition is a rule that determines whether a stock qualifies.

Examples:

```
Close > 100
RSI(14) > 60
Volume > 100000
Close > SMA(50)
```

Each condition evaluates to either:

- TRUE
- FALSE

For example:

If a stock's closing price is ₹250:

```
Close > 100
```

Result: TRUE.

If its closing price is ₹80:

Result: FALSE.

### B. Comparison Operators

These operators are used to compare market-data values.

|Operator|Meaning|Example|
|---|---|---|
|`>`|Greater than|Close > 100|
|`<`|Less than|RSI < 30|
|`>=`|Greater than or equal to|Volume >= 100000|
|`<=`|Less than or equal to|Close <= 500|
|`=`|Equal to|Close = Open|
|`!=`|Not equal to|Close != Open|

### C. Logical Operators

Logical operators combine multiple conditions.

There are three important operators.

**AND**

All conditions must be TRUE.

```
RSI > 60 AND Close > 100
```

Both conditions must be satisfied.

**OR**

At least one condition must be TRUE.

```
RSI > 70 OR Volume > 100000
```

Either condition can be satisfied.

**NOT**

Reverses the logical result of a condition.

```
NOT (RSI > 70)
```

This is TRUE when RSI is not greater than 70.

### D. Combining Conditions

Suppose you want stocks satisfying:

1. Price above ₹100.
2. RSI above 60.
3. Volume above 100,000.

Your screening logic becomes:

```
Close > 100
AND RSI(14) > 60
AND Volume > 100000
```

All three conditions must be TRUE.

This is essentially Boolean logic applied to financial market data.

---

# 6.3 How Does a Stock Screener Work Internally?

Let's understand the underlying processing from a software engineering perspective.

A typical stock screening system works through the following stages:

```
       STOCK UNIVERSE
              |
              v
        MARKET DATA
              |
              v
       DATA PROCESSING
              |
              v
     INDICATOR CALCULATION
              |
              v
       CONDITION ENGINE
              |
              v
       FILTER EVALUATION
              |
              v
       MATCHING STOCKS
              |
              v
        RESULTS DISPLAY
```

Let's understand each component.

|Component|Responsibility|
|---|---|
|Stock Universe|Defines which stocks to evaluate|
|Market Data|Provides prices, volume and OHLC|
|Data Processing|Organises and prepares market data|
|Indicator Calculation|Calculates RSI, SMA, EMA, etc.|
|Condition Engine|Interprets screening conditions|
|Filter Evaluation|Evaluates conditions against each stock|
|Results Display|Returns matching stocks|

### Example: Screening Engine

Imagine you have 500 stocks.

Your screening engine receives their market data and evaluates:

```python
def screen_stock(stock):
    return (
        stock["close"] > 100
        and stock["rsi"] > 60
        and stock["volume"] > 100000
    )
```

You execute this function against every stock.

```python
matching_stocks = [
    stock
    for stock in stocks
    if screen_stock(stock)
]
```

This is a simplified illustration of the underlying screening logic, not the actual implementation of Chartink.

### Static vs Dynamic Screening

**Static Screening:**

Evaluates conditions using a particular dataset or snapshot.

Example: Find stocks where yesterday's RSI was above 70.

**Dynamic Screening:**

Evaluates conditions as new market data becomes available.

Example: Identify stocks whose prices cross above their 50-period moving average during market hours.

Dynamic screening is particularly relevant to trading automation.

---

# Chapter 6: Quick Revision

|Concept|Meaning|
|---|---|
|Stock Screener|Tool that filters stocks using predefined conditions|
|Stock Scanner|Tool that identifies stocks matching specified conditions|
|Stock Universe|Collection of stocks being evaluated|
|Screening Condition|Rule used to identify qualifying stocks|
|Comparison Operator|Compares two values|
|Logical Operator|Combines multiple conditions|
|AND|All conditions must be TRUE|
|OR|At least one condition must be TRUE|
|NOT|Reverses a condition's logical result|
|Static Screening|Evaluates a particular dataset|
|Dynamic Screening|Evaluates conditions as new data arrives|
|Condition Engine|Evaluates screening rules|

## Developer Perspective: What You Should Understand

A stock screener is essentially a data-processing and rule-evaluation system.

Its fundamental operations are:

1. Retrieve market data.
2. Calculate technical indicators.
3. Evaluate user-defined conditions.
4. Filter matching instruments.
5. Return the results.

You can think of it as a filtering engine operating on financial datasets.

This understanding will help when we explore how screening platforms integrate with market-data providers and trading systems.

---
