
# Project 03 — Moving Average Strategy Backtesting

## Objective
Backtest a moving average crossover strategy and evaluate the impact of 0.1% transaction costs.

## Dataset
- Source: Yahoo Finance
- Stock: AAPL
- Period: 2006–2025
- Price type: Adjusted closing prices

## Strategy Rules
- SMA 50 > SMA 200: Buy if no stock is owned.
- Continue holding while SMA 50 > SMA 200.
- SMA 50 <= SMA 200: Sell all shares.
- Stay in cash until the next buying opportunity.

Trading decisions use the previous day's moving averages and execute at the current day's closing price.

## Assumptions
- Fully invest available capital when buying.
- Reinvest proceeds from completed trades.
- Cash earns no interest.
- Transaction cost: 0.1% of portfolio value per buy or sell.
- The final open investment is valued without selling.

## Key Formulas

Moving Average = Sum of Prices / Number of Prices

Trade Return = (Current Price - Purchase Price) / Purchase Price

Net Trade Return = (1 + Trade Return) × (1 - Transaction Cost)^2 - 1

## Results
- Completed trades: 9
- Open trades at the end: 1
- Total transactions: 19

| Strategy | Before Costs | After Costs |
|---|---:|---:|
| Buy and Hold | 12,062.49% | 12,050.33% |
| Moving Average | 3,483.19% | 3,415.72% |

After-cost results are approximate.

## Concept Notes

### Backtesting
Testing predefined trading rules using historical data.

### Moving Average
The average price over a specified number of trading days.

### Look-Ahead Bias
Using information that was not available at the time a trading decision had to be made.

### Compounding
Reinvesting profits or remaining capital into the next trade.

### Transaction Costs
Expenses incurred when buying or selling an investment.

### Buy and Hold
Purchasing a stock and continuously holding it without intermediate buying or selling.

## Conclusion
The moving average strategy generated lower historical total returns than buy and hold. Transaction costs further reduced its performance.

## Limitations
- Only one stock was tested.
- Slippage was not included.
- Risk-adjusted performance was not compared.
- Historical results do not guarantee future performance.
