# Manual validation checklist

No automated Pine compilation or backtest was performed for this package.

- [ ] Compile in TradingView Pine Editor v6.
- [ ] Test NQ, MNQ and QQQ on 1m, 5m, 15m and 30m charts.
- [ ] Compare session returns and VIX high against source charts at matched timestamps.
- [ ] Verify session reset, opening gap, holiday and shortened session behavior.
- [ ] Verify both Alphabet classes and one-company count.
- [ ] Verify impact arithmetic with aligned and offsetting returns; zero denominator and missing data.
- [ ] Test OTHERS thresholds and opposing-pressure veto, including unavailable ticker data.
- [ ] Check each filter independently, alert behavior and display toggles.
- [ ] Test external history limits and memory usage.
- [ ] Confirm default weights and ticker availability against dated authoritative holdings.
