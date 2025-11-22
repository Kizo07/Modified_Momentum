# Modified Momentum Strategy

## Overview
This project replicates the classic Momentum Portfolio strategy as detailed in Daniel and Moskowitz's seminal paper *"Momentum Crashes"* (2016) and proposes a modified approach to mitigate crash risk in modern markets.

Using CRSP data spanning from 1927 to 2024, we analyze the performance of the Winners-Minus-Losers (WML) strategy, identify the structural causes of momentum crashes, and implement a dynamic hedging strategy that significantly improves risk-adjusted returns in the post-2010 era.

## Key Features
*   **Replication:** Faithful replication of Daniel & Moskowitz (DM) and Kenneth French (KRF) momentum construction methodologies.
*   **Long-term Analysis:** Performance analysis covering nearly a century of market data (1927-2024).
*   **Crash Analysis:** Detailed investigation into momentum crashes, specifically focusing on the 2015-2016 and 2020 periods.
*   **Modified Strategy:** Implementation of a dynamic beta-switching strategy that protects against momentum crashes.

## Methodology

### 1. Portfolio Construction
*   **Universe:** NYSE, AMEX, and NASDAQ common stocks.
*   **Ranking:** Stocks are ranked based on returns from $t-12$ to $t-2$ (skipping $t-1$ to avoid short-term reversal).
*   **Deciles:** Portfolios are formed using decile breakpoints.
    *   *DM Approach:* Breakpoints based on all firms.
    *   *KRF Approach:* Breakpoints based on NYSE firms only.
*   **Weighting:** Value-weighted portfolios rebalanced monthly.

### 2. The "Momentum Crash" Phenomenon
Consistent with academic literature, our analysis confirms that momentum strategies suffer severe losses during market rebounds following panic states. This is driven by the **time-varying market beta** of the momentum portfolio, which becomes significantly negative during market declines. When the market rebounds sharply (e.g., 2009, 2020), the negative beta results in massive underperformance.

## The Modified Strategy

To address the crash risk, we implemented a dynamic switching strategy based on the momentum portfolio's exposure to the market.

*   **Signal:** 12-month rolling beta of the DM WML strategy against the Market.
*   **Rule:**
    *   If $\beta_{rolling} < -0.5$: Switch investment to the Market Index (Market-Rf).
    *   Otherwise: Remain invested in the Momentum Strategy (WML).

### Performance (2010 - 2024)
The modified strategy demonstrates superior performance compared to the traditional momentum strategy and the broad market.

*   **Drawdown Mitigation:** Successfully avoided the depth of the 2015-2016 and 2020 momentum crashes.
*   **Risk-Adjusted Returns:** The modification increased the Sharpe Ratio from **0.38** (Original DM) to **0.68** (Modified).
*   **Cumulative Returns:** By early 2024, the modified strategy achieved significantly higher cumulative returns than both the original strategy and the market benchmark.

## Dependencies
*   Python 3.x
*   Pandas & NumPy
*   Matplotlib & Seaborn
*   WRDS (Wharton Research Data Services)
*   Pandas Datareader

## References
1.  Daniel, K., & Moskowitz, T. J. (2016). Momentum crashes. *Journal of Financial Economics*, 122(2), 221-247.
2.  Jegadeesh, N., & Titman, S. (1993). Returns to buying winners and selling losers: Implications for stock market efficiency. *The Journal of Finance*, 48(1), 65-91.
