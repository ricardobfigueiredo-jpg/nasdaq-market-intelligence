 # Nasdaq Market Intelligence

[![TradingView](https://img.shields.io/badge/TradingView-Open%20Indicator-2962FF?style=for-the-badge)](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Pine Script](https://img.shields.io/badge/Pine%20Script-v6-blue?style=for-the-badge)](https://www.tradingview.com/pine-script-docs/)
[![Version](https://img.shields.io/badge/Version-3.3.0-orange?style=for-the-badge)](CHANGELOG.md)
[![Open Source](https://img.shields.io/badge/Open%20Source-Contributions%20Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

## Overview

Nasdaq Market Intelligence is an open-source TradingView indicator
designed to combine technical analysis, weighted market breadth,
volatility analysis, and liquidity detection into a unified market
intelligence framework.

Traditional technical indicators primarily analyze price action.
This project extends that approach by incorporating the weighted
influence of major Nasdaq-100 companies and volatility conditions
into the decision-making process.

The indicator is designed for traders, quantitative analysts,
researchers, and developers interested in understanding the broader
market dynamics behind Nasdaq price movements.

## Official TradingView Publication

The indicator is publicly available on TradingView.

### [Launch Nasdaq Market Intelligence on TradingView](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/)

No manual source code installation is required when using the
published indicator.

This GitHub repository serves as the official development,
documentation, and community collaboration hub for the project.

- **TradingView:** Direct access to the published indicator.
- **GitHub:** Source code, documentation, methodology, version
  history, and community contributions.

## Indicator Preview

[View the indicator and chart preview on TradingView](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/)

The dashboard provides a consolidated view of daily market
performance, volatility, liquidity levels, weighted market impact,
and trade confirmation conditions.

[![Nasdaq Market Intelligence - TradingView Preview](assets/tradingview-v3.3-preview.png)](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/)

*Nasdaq Market Intelligence v3.3 Lite running on TradingView.*

## Key Features

### 1. Weighted MAG7 Market Breadth

Tracks the performance of the Magnificent Seven:

- Apple (AAPL)
- Microsoft (MSFT)
- Nvidia (NVDA)
- Amazon (AMZN)
- Alphabet (GOOGL and GOOG)
- Meta Platforms (META)
- Tesla (TSLA)

Unlike traditional equal-weight market breadth indicators, this
project incorporates configurable Nasdaq-100 component weights
to estimate the relative influence of each company.

The indicator displays:

- Number of companies advancing.
- Number of companies declining.
- Weighted daily performance.
- Relative market impact.
- Estimated index contribution through dashboard tooltips.

Alphabet's two share classes are considered in the weighted
calculation while being counted as one company.

### 2. Additional Market Leaders (OTHERS)

The indicator monitors additional influential Nasdaq-100 companies
outside the Magnificent Seven.

Examples include:

- Broadcom (AVGO)
- Advanced Micro Devices (AMD)
- Micron Technology (MU)
- Costco (COST)
- Cisco Systems (CSCO)
- Palantir Technologies (PLTR)

The selection and relevance of these companies are controlled
through configurable weight and impact thresholds.

This feature helps identify situations where companies outside
the MAG7 are exerting significant directional influence.

The OTHERS group can also act as a complementary confirmation
filter when its calculated market impact becomes significant.

### 3. VIX Volatility Analysis

Monitors volatility conditions through:

- Current VIX value.
- Daily percentage change.
- Intraday maximum.
- Positive volatility spikes.
- Volatility retractions.
- Rising and falling volatility conditions.

Users can configure the volatility reference, spike thresholds,
retraction requirements, and confirmation parameters.

Daily volatility measurements are separated from chart-based
technical entry conditions.

### 4. Liquidity Sweep Detection

Identifies potential liquidity sweeps around:

- Previous Day High (PDH).
- Previous Day Low (PDL).

The indicator detects price movements beyond these levels followed
by a return inside the previous range.

These events can arm potential trade setups, subject to additional
confirmation filters.

A liquidity sweep alone does not guarantee a market reversal.

### 5. Market Weakness and Exhaustion

Evaluates potential rejection and exhaustion conditions using:

- Relative Volume (RVOL).
- Upper candle wick percentage.
- Lower candle wick percentage.
- Configurable rejection thresholds.

These measurements are technical proxies for potential market
weakness. They do not directly measure institutional order flow
or prove institutional absorption.

### 6. Configurable Trade Confirmation

BUY and SELL signals can incorporate:

- Liquidity sweep confirmation.
- Weighted MAG7 alignment.
- Additional market leader influence.
- VIX expansion and retraction.
- Inverse volatility direction.
- Relative volume.
- Candle rejection.
- Microstructure breaks.

Individual confirmation filters can be enabled or disabled
according to the user's analytical approach.

### 7. Customizable Moving Average Bands

Includes three independently configurable moving average envelopes.

Supported moving average types:

- EMA
- SMA
- WMA
- RMA
- VWMA
- HMA

Each band supports configurable lengths, percentage distances,
and center-line visibility.

### 8. Interactive Market Dashboard

The dashboard provides a compact overview of market conditions
with explanatory tooltips.

Available modules:

| Module | Description |
|---|---|
| PDH / PDL | Previous-day liquidity reference levels |
| VIX CHANGE | Daily volatility change and current VIX value |
| VIX PEAK | Highest volatility level recorded during the session |
| MAG7 | Daily weighted performance and relative market impact |
| OTHERS | Performance and impact of additional market leaders |
| WEAKNESS | Relative volume and weakness filter status |
| LONG FILTERS | Bullish setup and confirmation status |
| SHORT FILTERS | Bearish setup and confirmation status |

Hover over the question mark or dashboard cells to access
additional explanations and calculated values.

Dashboard position, size, transparency, and visibility
are configurable.

## Dashboard Interpretation

| Status | Meaning |
|---|---|
| READY | Required liquidity reference levels are available |
| RISING | Volatility is increasing under the current direction logic |
| FALLING | Volatility is decreasing under the current direction logic |
| MONITOR | No specific volatility condition is currently identified |
| SPIKE | Volatility has reached the configured spike threshold |
| FILTER OFF | The corresponding confirmation filter is disabled |
| OPTIONAL | The corresponding filter is not mandatory |
| REQUIRED | The corresponding filter is mandatory |
| WAIT SWEEP | Waiting for a qualifying liquidity sweep |
| SWEEP ARMED | A liquidity sweep has activated a potential setup |
| WAIT | One or more required conditions remain unsatisfied |
| PASS | Enabled confirmation filters have been satisfied |
| NO DATA | Required market data is unavailable |

A PASS status does not necessarily represent a confirmed trade.
The complete entry conditions must also be satisfied.

## Mathematical Methodology

### Daily Return

Daily performance is calculated relative to the configured
daily reference.

```text
Daily Return (%) = ((Current Price / Reference Price) - 1) × 100
```

Depending on the configuration, the reference can represent
the session opening price or the previous daily closing price.

### Weighted Group Performance

```text
Weighted Return = SUM(Weight × Daily Return) / SUM(Weight)
```

Companies with greater index weights have a greater influence
on the group's weighted performance.

### Estimated Index Contribution

When weights and returns are expressed as percentages:

```text
Company Contribution (pp) = Index Weight × Daily Return / 100

Group Contribution (pp) = SUM(Company Contributions)
```

This represents an estimated contribution in percentage points,
rather than an exact attribution of Nasdaq-100 index movements.

### Relative Market Impact

```text
Absolute Monitored Impact =
    SUM(ABS(Individual Company Contributions))

Group Impact (%) =
    ABS(Net Group Contribution)
    / Absolute Monitored Impact × 100
```

Relative market impact measures the group's net directional
contribution against the absolute contribution of the monitored
companies.

MAG7 and OTHERS impact percentages may not add up to 100% because
positive and negative contributions can offset each other within
each group.

The impact percentage does not represent the percentage of the
entire Nasdaq-100 movement explained by the group.

### Relative Volume

```text
RVOL = Current Candle Volume / Historical Average Volume
```

| RVOL | Interpretation |
|---:|---|
| 0.50x | Half of the average volume |
| 1.00x | Average volume |
| 1.50x | 50% above average |
| 2.00x | Twice the average volume |
| 3.00x | Three times the average volume |

## Timeframe Architecture

The indicator separates daily market context from chart-based
technical analysis.

| Daily Market Context | Chart-Based Analysis |
|---|---|
| MAG7 daily performance | Liquidity sweeps |
| OTHERS daily performance | Relative volume |
| Weighted market impact | Candle rejection |
| Daily VIX change | Microstructure breaks |
| Intraday VIX maximum | Moving average bands |

Daily market measurements are intended to remain consistent
when switching between intraday chart timeframes.

Historical sampling, market sessions, data availability,
and external request limits may produce differences in
historical calculations and signal timing.

## Installation

### Option 1 — TradingView (Recommended)

1. Open the [official TradingView indicator](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/).
2. Sign in to your TradingView account.
3. Add the indicator to your chart or save it to your favorites.
4. Open an NQ, MNQ, QQQ, or Nasdaq-100 chart.
5. Customize the indicator settings according to your needs.

No manual source code installation is required.

### Option 2 — Manual Installation

1. Clone or download this repository.
2. Open the `src/` directory.
3. Open `Nasdaq_MAG7_VIX_v3_3_Lite.pine`.
4. Copy the Pine Script source code.
5. Open the TradingView Pine Editor.
6. Paste and save the source code.
7. Select "Add to chart".
8. Configure the indicator settings.

This option is recommended for developers, researchers,
and users interested in modifying the underlying logic.

## Repository Structure

```text
nasdaq-market-intelligence/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .gitignore
├── src/
│   └── Nasdaq_MAG7_VIX_v3_3_Lite.pine
├── assets/
├── docs/
│   ├── methodology.md
│   └── validation.md
└── .github/
    ├── pull_request_template.md
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## Performance Optimization

The Lite version was designed to reduce the computational
and memory requirements associated with external market data.

Optimizations include:

- Limited external historical data requests.
- Reduced data retrieval per monitored symbol.
- Efficient daily performance calculations.
- Compact dashboard rendering.
- Configurable historical data limits.

These optimizations are intended to improve compatibility with
TradingView's Pine Script execution and memory constraints.

## Limitations and Transparency

- Index weights are configurable and are not automatically
  synchronized with official Nasdaq-100 rebalancing data.
- The monitored companies represent a subset of the Nasdaq-100.
- Weighted market impact is an estimate, not official index
  performance attribution.
- Market data availability depends on TradingView and its
  associated data providers.
- Session definitions and historical data sampling can affect
  calculations.
- Technical signals do not guarantee profitable outcomes.
- The project has not undergone comprehensive independent
  backtesting or financial model validation.
- Liquidity sweeps and rejection patterns are technical proxies,
  not direct measurements of institutional trading activity.

Transparency, reproducibility, and continuous validation are
central objectives of this project.

## Documentation

Additional technical information is available in:

- [Mathematical Methodology](docs/methodology.md)
- [Validation Guidelines](docs/validation.md)
- [Version History](CHANGELOG.md)
- [Contribution Guidelines](CONTRIBUTING.md)

## Roadmap

The following features are proposed for future development:

| Version | Proposed Feature |
|---|---|
| v3.3 | Public release and weighted market impact dashboard |
| v3.4 | Individual company contribution ranking |
| v3.5 | Market breadth divergence detection |
| v3.6 | Directional pressure acceleration analysis |
| v3.7 | Market regime detection |
| v3.8 | Comparative VIX and VXN analysis |
| v3.9 | Composite Market Intelligence Score |
| v4.0 | Strategy implementation and systematic backtesting |

Future versions are subject to technical validation,
community feedback, and development priorities.

## Community and Contributions

Nasdaq Market Intelligence is an independent open-source
initiative welcoming contributions from:

- Software engineers.
- Pine Script developers.
- Quantitative analysts.
- Financial market researchers.
- Traders.
- Data scientists.
- Market structure enthusiasts.

Contributions are particularly welcome in the following areas:

- Mathematical model improvements.
- Weighted market breadth analysis.
- Historical validation and backtesting.
- Performance and memory optimization.
- Market regime detection.
- Volatility analysis.
- Dashboard visualization.
- Documentation and usability.

Please review the [Contribution Guidelines](CONTRIBUTING.md)
before submitting a pull request.

Found a bug or have a feature suggestion?

[Open a GitHub Issue](https://github.com/ricardobfigueiredo-jpg/nasdaq-market-intelligence/issues)

## About the Author

**Ricardo Borges de Figueiredo**

Solutions Engineer, Software Engineer, and Technology Architect
with over 14 years of experience in software development,
systems integration, solution architecture, and technology
innovation.

Nasdaq Market Intelligence is an independent initiative focused
on combining software engineering, quantitative analysis,
and financial market intelligence.

The project aims to encourage transparent methodologies,
technical experimentation, and community-driven innovation.

### Connect

- [LinkedIn](https://www.linkedin.com/in/ricardoborgesfigueiredo/)
- [GitHub](https://github.com/ricardobfigueiredo-jpg)
- [TradingView Indicator](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/)

## License

This project is licensed under the MIT License.

You are free to use, study, modify, distribute, and contribute
to this project, including for commercial purposes, subject
to the terms of the license.

See the [LICENSE](LICENSE) file for the complete license terms.

Copyright (c) 2026 Ricardo Borges de Figueiredo.

## Disclaimer

This project is provided for educational, analytical,
and research purposes only.

It does not constitute financial or investment advice.
The indicator does not guarantee trading performance
or profitable results.

Users are responsible for independently validating the
indicator's calculations and making their own trading decisions.

## Support the Project

If you find this project useful, consider:

- Starring the repository on GitHub.
- Sharing the indicator on TradingView.
- Reporting issues and suggesting improvements.
- Contributing code or documentation.
- Participating in technical discussions.

---

**Nasdaq Market Intelligence**

*Connecting price action, volatility, weighted market breadth,
and software engineering.*

[TradingView](https://www.tradingview.com/script/7q5K61CF-Nasdaq-Liquidity-MAG7-VIX-Exhaustion-v3-3-Lite/) |
[GitHub](https://github.com/ricardobfigueiredo-jpg/nasdaq-market-intelligence) |
[LinkedIn](https://www.linkedin.com/in/ricardoborgesfigueiredo/)
