English  |  中文  |  日本語  |  한국어  |  العربية  |  Español  |  Bahasa Indonesia 

 Vibe-Trading: Your Personal Trading Agent 

   One Command to Empower Your Agent with Comprehensive Trading Capabilities 

    📄 Read the Technical Report &nbsp;   

   GitHub topic rankings by stars  · Nov 4, 2026 
   #1 Backtesting  &nbsp;·&nbsp;
   #3 Algorithmic Trading  &nbsp;·&nbsp;
   #4 Quantitative Finance 

   Website  &nbsp;&middot;&nbsp;
   Docs  &nbsp;&middot;&nbsp;
   News  &nbsp;&middot;&nbsp;
   Features  &nbsp;&middot;&nbsp;
   Shadow Account  &nbsp;&middot;&nbsp;
   Demo  &nbsp;&middot;&nbsp;
   Quick Start  &nbsp;&middot;&nbsp;
   Examples  &nbsp;&middot;&nbsp;
   API / MCP  &nbsp;&middot;&nbsp;
   Roadmap  &nbsp;&middot;&nbsp;
   Contributors 

  🎮  What if you ran the central bank?  Set interest rates, fight inflation, and avoid a recession in  Twelve Months at the Bank , built with  Game-Anything .

## 📰 News
- **2026-12-19** 🚀 **[v0.1.21](https://github.com/HKUDS/Vibe-Trading/releases/tag/v0.1.21) — A rebuilt research and trading engine.** `pip install -U vibe-trading-ai==0.1.21`
  - [The cleanup is complete. External pull requests are welcome again.](CONTRIBUTING.md)
  - **Paper reviews and IBKR fill corrections** — Compare two [project reviews](guides/research.md#check-paper-evidence-and-performance) to see how many trading sessions Paper confirmed between them. If earlier records changed, the comparison flags the difference and keeps both snapshots intact. Query [IBKR](guides/portfolio-and-brokers.md#trading-connectors-fastest-path) with `--include-executions` and an order filled in three parts shows three IDs. A correction lists the latest revision and the IDs it replaced. Two simultaneous confirmations of the same live trading proposal can activate only one mandate.

- **2026-12-18** 📈 **Alpha Zoo V2 and Backtest V2, from rankings to fills** — Pick two factors in [Alpha Zoo](guides/research-lab.md#from-alpha-zoo-to-a-saved-cash-portfolio), rank six US stocks each week and hold the top two. In a [daily backtest](guides/research-lab.md#use-the-paper-ledger-for-a-python-stock-strategy), signals from the close drive orders at the next open. Cap each order at 5% of average daily volume over the past 20 sessions, then compare target positions with simulated fills, fees and slippage. Check out-of-sample returns in [Research Lab](guides/research-lab.md#train-select-freeze-test) before starting a Paper account with the same strategy.

- **2026-12-17** 📊 **Portfolio weight alerts and slippage tests** — Set a [three-percentage-point alert](guides/portfolio-and-brokers.md#research-a-change-in-portfolio-weight) for AAPL. If its weight rises from 10% to 13% between snapshots, open the alert in your research inbox and [compare accounts](guides/portfolio-and-brokers.md#compare-independently-funded-accounts). Replay the same prices in [Research Lab](guides/research-lab.md#reusable-inputs-and-execution-costs) with five extra basis points of slippage to see ho
