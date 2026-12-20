# Rustam Agayev

**Financial Markets Trader & Quantitative Researcher** · Baku, Azerbaijan

16 years in financial markets — equities and options on the NYSE and spot instruments on the FOREX market. I turn discretionary trading experience into rule-based, statistically tested algorithmic systems and run the full cycle myself: strategy research, backtesting, live execution and operational monitoring.

Capital preservation, disciplined position sizing and measurable results are the principles behind my work.

---

## Projects

### JLimitNT — Probability scanner & automated trading system
`FOREX · 15+ currency pairs` · `MQL5 · MetaTrader 5` · **Live since June 2026**

A multi-symbol scanner that estimates the probability of a correction after an impulse move from historical data, connected to an automated execution robot.

- **Probability model** — impulses are detected with a reversal-threshold ZigZag; the size and duration of the current impulse are scored by their percentile position in the historical distribution. Five filter thresholds, static and ATR-based dynamic modes.
- **Architecture** — 12-file modular structure: 2 experts (scanner and trader), 5 library modules, 3 indicators, 1 script.
- **Execution & risk** — counter-trend reversal entry; position size as a percentage of balance or a fixed amount; 50% of the lot closed at the first target and the stop moved to entry.
- **Backtest** — 15+ currency pairs across 5 filters on 3 years of M5 history (Jul 2023 – Jul 2026).
- **Key finding** — the strategy works on low- and medium-volatility pairs (USD majors, CAD crosses) and loses on high-volatility GBP and AUD crosses.
- **Live operation** — runs on 13 charts across two MetaTrader 5 terminals; every trade is posted to a Telegram channel in real time. Four root causes of the gap between live and backtest results were found and fixed.

### Sin — Order-flow research platform
`CME futures (NQ, MNQ)` · `C# (.NET 10) · Python · DuckDB · Polars` · **Research stage since September 2026**

Research infrastructure that extracts tick-level order-flow data from the ATAS platform, stores it, and puts trading models through statistical testing.

- **Data bridge** — a C# export module for ATAS, the only programmatic path to the platform's data.
- **Storage & processing** — Parquet files, DuckDB queries, Polars; prices stored as integer ticks.
- **Data volume** — 172.9 million MNQ ticks (64 sessions); 3 months of full-session NQ data.
- **Testing tools** — backtest engine, ablation system, random-entry baseline, commission model; 71 automated tests.
- **Model validation** — 3 mechanical trading models and 7 order-flow mechanics tested; none showed positive expectancy after costs.
- **Statistical verdict** — the NQ scalp model returned −0.0106 R expectancy over 72,200 trades (3.4σ below the random baseline) and was rejected.
- **Robustness** — a fractal-sweep strategy was tested across 20 Renko grid offsets; no stable edge was found, so it was not released to live trading.

> Source code for both projects is private.

---

## Experience

| Period | Role | Company |
|---|---|---|
| Jun 2026 – present | Quantitative Trader & Strategy Developer | Self-employed |
| Jan 2021 – Feb 2022 | Equity Trader (NYSE) | Trading World, Saint Petersburg |
| Nov 2019 – Dec 2020 | Options Trader (NYSE options, FOREX) | FINADCO ASC, Baku |
| 2009 – 2019 | Trader & Portfolio Manager | Broker companies, Baku |

Brokers and firms worked with: TeleTrade, Invest-AZ, Unicapital, Interactive Brokers, FxPro, Dukascopy, Exante, BKS Broker, Avrora (United Traders).

---

## Tools

**Platforms:** MetaTrader 5 · ATAS · Bloomberg Terminal · MetaTrader Strategy Tester
**Programming:** MQL5 · Python · C# (.NET)
**Data & analysis:** Parquet · DuckDB · Polars · Microsoft Excel

## Core skills

- **Markets:** NYSE equities, US equity options, FOREX spot; scalping, intraday and swing trading
- **Analysis:** technical analysis, fundamental and macro analysis, order flow, footprint, Market Profile, VWAP, cumulative delta
- **Quant research:** formalising trade ideas into rules, backtesting and ablation, random-baseline comparison, robustness checks, commission and latency modelling
- **Risk management:** stop-loss discipline, percent and fixed-amount position sizing, partial take-profit and break-even, drawdown control
- **Algorithmic execution:** building, running and diagnosing trading robots; signal scanners; real-time alert systems

## Education

BBA in Business Administration — Azerbaijan State University of Economics (UNEC), 2005–2009

## Languages

Azerbaijani · Russian · English

## Contact

[LinkedIn](https://www.linkedin.com/in/%D1%80%D1%83%D1%81%D1%82%D0%B0%D0%BC-%D0%B0-3b898a1b6/) · rustamagayev@yahoo.com
