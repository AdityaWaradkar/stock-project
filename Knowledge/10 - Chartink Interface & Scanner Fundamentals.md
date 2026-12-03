## 10.1 Chartink Dashboard and Interface

Open the official website:

**[Chartink – Stock Screener](https://chartink.com/?utm_source=chatgpt.com)**

Chartink provides several functionalities through its web interface.

The important areas to understand are:

|Component|Purpose|
|---|---|
|Home|Access market-analysis features|
|Screeners|Discover and create stock scanners|
|Create Scan|Build custom screening conditions|
|Charts|Visualise stock price movements|
|Dashboards (Atlas)|Organise scans, charts and market information|
|Watchlists|Maintain collections of selected stocks|
|Alerts|Receive notifications when scan conditions are satisfied|

The interface may change over time, but these are the major functional areas.

### Two important areas

**1. Screeners**

This is where you'll spend most of your time initially.

You can:

- Create custom scanners.
- Explore existing scanners.
- Configure technical indicators.
- Combine multiple conditions.
- Run scans and view matching stocks.

**2. Atlas Dashboard**

Atlas provides a dashboard-oriented interface for monitoring market information.

You can organise:

- Stock scans.
- Charts.
- Watchlists.
- Market-analysis information.

Think of it as a configurable market-monitoring dashboard.

---

## 10.2 Stock Universe and Market Segments

Before creating a scanner, you need to understand what stocks it will evaluate.

This is called the stock universe.

Chartink provides different segments and instrument selections.

Examples include:

|Segment|Description|
|---|---|
|Cash|Equity market stocks|
|Futures|Futures instruments|
|Watchlist|Stocks from your selected watchlist|
|NIFTY 50|Stocks belonging to the NIFTY 50 universe|
|NIFTY 500|Stocks belonging to the NIFTY 500 universe|

The available selections depend on the platform's supported segments.

### Why does the stock universe matter?

Suppose you create this scanner:

```
RSI(14) > 70
AND
Close > SMA(50)
```

If your selected universe is NIFTY 50, Chartink evaluates the conditions against that universe.

If your selected universe is NIFTY 500, it evaluates a much larger collection of stocks.

The screening conditions remain the same, but the results can differ.

**Developer perspective:** The stock universe is essentially the input dataset against which your filtering logic operates.

---

## 10.3 Scanner Creation and Configuration

This is the most important practical section.

Let's understand how to create a scanner.

### Step 1: Open Create Scan

Visit Chartink and navigate to its scanner creation interface.

You can start creating a scanner from scratch.

### Step 2: Select the Stock Universe

Choose the segment or stock universe you want to scan.

For our initial example, assume you're scanning NSE cash-market stocks.

### Step 3: Add Screening Conditions

Suppose you want to identify stocks satisfying:

1. Closing price above ₹100.
2. RSI greater than 60.
3. Closing price above its 50-day SMA.

Your conditions are:

```
Latest Close > 100

AND

Latest RSI(14) > 60

AND

Latest Close > SMA(Close, 50)
```

Here:

- Close represents the closing price.
- RSI(14) calculates the 14-period RSI.
- SMA(Close, 50) calculates the 50-period simple moving average.
- AND ensures all conditions must be satisfied.

### Step 4: Configure Timeframes

Chartink supports different timeframes.

For example:

- Daily.
- Weekly.
- Monthly.
- Intraday intervals.

You can configure the timeframe associated with an indicator or stock attribute.

For example:

```
Daily RSI(14) > 60
```

This evaluates daily RSI.

An intraday RSI condition evaluates RSI using the selected intraday timeframe instead.

### Step 5: Run the Scanner

Once you've configured your conditions, execute the scan.

Chartink evaluates the selected stock universe and returns matching stocks.

### Step 6: Save the Scanner

You can save your scanner to access and run it again.

Chartink also provides options for exploring existing community-created scanners.

**Official reference:** [Chartink Scanner User Guide](https://chartink.com/articles/scanner/scanner-user-guide/?utm_source=chatgpt.com)

---

## 10.4 Understanding Scan Results

After executing a scanner, Chartink displays stocks satisfying your configured conditions.

For example:

Suppose your scanner returns:

|Stock|Close|RSI (14)|SMA (50)|
|---|--:|--:|--:|
|Stock A|₹250|68|₹230|
|Stock B|₹180|72|₹170|
|Stock C|₹320|55|₹300|

Your conditions are:

```
Close > 100
AND RSI(14) > 60
AND Close > SMA(50)
```

Results:

|Stock|Result|Reason|
|---|---|---|
|Stock A|Pass|All conditions satisfied|
|Stock B|Pass|All conditions satisfied|
|Stock C|Fail|RSI is below 60|

Only Stock A and Stock B should appear in the matching results.

### Understanding Scan Frequency

An important distinction is how frequently a scanner evaluates its conditions.

**End-of-Day Scanning**

Uses daily market data.

Example: Identify stocks whose daily RSI is above 70.

**Intraday Scanning**

Uses intraday market data.

Example: Identify stocks whose 5-minute closing price crosses above their 20-period moving average.

Chartink's available intraday timeframes and alert configurations depend on its subscription and feature availability.

Refer to its official documentation:

[Chartink Stock Screener FAQ](https://chartink.com/articles/scanner/stock-screener-faq/?utm_source=chatgpt.com)

---

