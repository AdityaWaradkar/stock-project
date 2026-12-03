## 9.1 What is Chartink?

Chartink is an Indian stock-market analysis platform primarily used for:

- Screening stocks based on technical indicators.
- Filtering stocks using fundamental parameters.
- Creating custom stock scanners.
- Identifying stocks satisfying specific trading conditions.
- Monitoring scanners through alerts.
- Analysing historical and intraday market data.

Official website: [Chartink](https://chartink.com/?utm_source=chatgpt.com)

### What problem does Chartink solve?

Imagine there are thousands of stocks in the Indian stock market.

You want to identify stocks satisfying these conditions:

1. Current price is above ₹500.
2. RSI is above 60.
3. Current volume is greater than average volume.
4. Price is above its 50-day moving average.

Manually checking every stock would be inefficient.

Chartink allows you to define these conditions and automatically identifies matching stocks.

This functionality is called **Stock Screening**.

## 9.2 How Does Chartink Work?

From a software engineering perspective, think of Chartink as a market-data analysis and rule-evaluation platform.

Its simplified workflow looks like this:

```
       MARKET DATA
            |
            v
      DATA PROCESSING
            |
            v
    INDICATOR CALCULATION
            |
            v
     SCANNER CONDITIONS
            |
            v
      FILTER EVALUATION
            |
            v
     MATCHING STOCKS
            |
            v
       SCAN RESULTS
            |
            v
          ALERTS
```

For example:

You configure a scanner:

```
Close > 500
AND
RSI(14) > 60
AND
Close > SMA(50)
```

Chartink evaluates these conditions against the selected stock universe and returns matching stocks.

You don't need to write Python or SQL to create these scanners. Chartink provides a visual interface for constructing screening conditions. [Chartink](https://chartink.com/articles/scanner/scanner-user-guide/?utm_source=chatgpt.com)

## 9.3 Core Features of Chartink

Understand these major features.

|Feature|Purpose|
|---|---|
|Stock Screener|Filters stocks using predefined conditions|
|Technical Indicators|Uses RSI, SMA, EMA, MACD, ADX, etc.|
|Fundamental Filters|Filters stocks using financial metrics|
|Intraday Scanners|Identifies stocks based on intraday conditions|
|Historical Scanners|Evaluates conditions using historical data|
|Custom Scanners|Allows users to define their own screening logic|
|Alerts|Notifies users when stocks match scanner conditions|
|Charts|Visualises stock prices and technical indicators|
|Watchlists|Allows users to maintain collections of stocks|

Chartink also provides custom indicator functionality and different scanning timeframes. Some features and timeframe availability depend on the subscription plan. [Chartink](https://chartink.com/articles/alerts/alerts-guide/?utm_source=chatgpt.com)

## 9.4 Where Does Chartink Fit in a Trading Workflow?

Consider a hypothetical automated trading workflow:

```
       INDIAN STOCK MARKET
                |
                v
          MARKET DATA
                |
                v
             CHARTINK
                |
                v
       CUSTOM STOCK SCANNER
                |
                v
        MATCHING STOCKS
                |
                v
             ALERT
                |
                v
       AUTOMATED TRADING SYSTEM
                |
                v
            OPENALGO
                |
                v
          BROKER API
                |
                v
         ORDER EXECUTION
```

This illustrates one possible integration architecture, not a requirement that every Chartink scanner must use OpenAlgo.

The important distinction:

- **Chartink:** Identifies stocks satisfying specified conditions.
- **OpenAlgo:** Provides trading infrastructure and broker integrations for automated order execution.

We'll explore how these platforms communicate when we reach the integration section.

---

# Chapter 9: Quick Revision

|Concept|Understanding|
|---|---|
|Chartink|Stock screening and market analysis platform|
|Scanner|Set of conditions used to identify stocks|
|Stock Universe|Collection of stocks being scanned|
|Technical Filters|Conditions based on technical indicators|
|Fundamental Filters|Conditions based on company financial metrics|
|Alerts|Notifications generated from scanner matches|
|Intraday Scanner|Scanner operating on intraday data|
|Custom Scanner|User-defined screening logic|

### Official Documentation

I recommend keeping these two resources accessible:

1. [Chartink Official Website](https://chartink.com/?utm_source=chatgpt.com)
2. [Chartink Scanner User Guide](https://chartink.com/articles/scanner/scanner-user-guide/?utm_source=chatgpt.com)

---

