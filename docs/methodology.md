# Methodology and limitations

The default return reference is regular-session open; previous session close is optional. VIX uses one-minute cumulative data. Equities use cumulative regular-session returns evaluated at chart resolution. Therefore values are session-based, not individual candle returns, but synchronization and historical sampling may differ across chart timeframes. Previous-day chart levels follow the chart instrument's session, not necessarily the equity session.

Weights are editable static inputs inherited from v3.3. They are not live official index weights. Their provenance and current accuracy have not been independently verified for this release. Verify against current Nasdaq-100 or QQQ holdings before relying on them. QQQ holdings are only a proxy for index weights. The OTHERS universe is a fixed list of 18 candidates, not automatic index discovery. The default individual cutoff is 2%; impact cutoff 15%; weighted return cutoff 0.30%; net contribution cutoff 0.05 pp. Check SPCX and all other tickers against your feed.

Missing MAG7 data prevents its confirmation when required. Missing eligible OTHERS data makes its impact unavailable and the opposing-pressure filter non-blocking. A zero gross denominator produces unavailable impact. Flat constituents are not counted as advancing or declining.

External history defaults to 12,000 bars; equity requests are capped at 3,000. Historical coverage is limited; early sessions may lack a reference. Real-time values can change before bar close. No claim of non-repainting or exact cross-timeframe equality is made. Relative volume and rejection wicks are proxies, not direct institutional order flow. Signals use completed chart candles and do not include execution costs or fills.
