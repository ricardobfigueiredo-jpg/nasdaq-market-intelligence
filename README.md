# Nasdaq Market Intelligence

**Pine Script v6 · TradingView · v3.3 Lite**

An open-source indicator project for combining Nasdaq-100 weighted market breadth, volatility context and liquidity-sweep confirmation on intraday charts (NQ, MNQ, QQQ).

## Features
- Previous-day high/low and liquidity sweep/reclaim or rejection detection.
- VIX session return, current level, session high and spike/retraction tracking.
- MAG7 weighted session returns and advancing/declining company counts; both Alphabet share classes are included but counted as one company.
- Configurable OTHERS basket with individual weight, relative impact, return and contribution thresholds.
- Optional opposing-pressure filter, relative volume, rejection wick and microstructure confirmation.
- Three configurable moving-average envelopes, alerts and compact dashboard with hover tooltips.
- Bounded external history to reduce memory consumption.

![Earlier dashboard preview](assets/dashboard-v3.1.webp)

*Historical screenshot from v3.1; v3.3 replaces the displayed contribution in pp with impact percentages and adds tooltips.*

## Installation
1. Open [TradingView](https://www.tradingview.com/) and an intraday chart.
2. Open Pine Editor and paste the contents of [the script](src/Nasdaq_MAG7_VIX_v3_3_Lite.pine).
3. Save and select Add to chart.
4. Review ticker availability, weights and filter settings. Hover over dashboard cells for explanations.

## Dashboard
| Module | Meaning |
|---|---|
| PDH / PDL | Previous completed chart daily high and low; READY means available. |
| VIX CHANGE | Session return and current level; RISING/FALLING refer to chart-bar direction. |
| VIX PEAK | Session maximum return and level; FILTER OFF refers to the optional retraction filter. |
| MAG7 / OTHERS | Up/down counts, weighted return and relative impact. |
| WEAKNESS | Relative volume; OPTIONAL means the weakness filter is not required. |
| LONG / SHORT FILTERS | Sweep state and enabled filter status; PASS alone is not an entry. |

## Methodology
For constituent weight `w` and session return `r` (both in percent), contribution in percentage points is `c = w*r/100`. Group weighted return is `100*sum(c)/sum(w)`. Group impact is `100*abs(sum(c))/sum(abs(c))`, where the denominator covers both monitored baskets. Impacts can sum to less than 100% due to offsetting constituents. They are not shares of the actual index move.

OTHERS only blocks an opposing signal when enabled and all significance thresholds are met. See [methodology and limitations](docs/methodology.md).

## Validation and contributions
This is an indicator, not a backtested strategy. See [validation checklist](docs/validation.md) and [contribution guide](CONTRIBUTING.md). Issues and pull requests are welcome.

## License
MIT is proposed; see LICENSE for the intended terms, subject to repository owner's approval before publication.

Educational and research use. No guarantee of accuracy, profitability or suitability. Not affiliated with Nasdaq, Cboe, Invesco or TradingView.
