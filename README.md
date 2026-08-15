# Factor ETF Selection (UK-Listed)

**Universe:** Factor ETFs and leveraged ETPs listed on the London Stock Exchange.

**Summary:** A systematic factor-rotation framework for ranking factor ETFs and leveraged ETPs according to relative trend strength. The output is a selection of ETFs and/or ETPs that are currently outperforming the benchmark (if any).

The model first determines the prevailing regional regime across the US, Developed and Emerging Markets, dynamically selecting the strongest region as the benchmark against which the wider investment universe is assessed.

Each asset is scored on its performance relative to the selected benchmark using weighted 1-, 3-, 6- and 12-month momentum, position relative to its 50-day EMA, and a volatility penalty. The resulting scores are standardised into cross-sectional z-scores and ranked, while ADX-based filters identify assets exhibiting sufficiently strong and strengthening relative trends. The framework also reports ADX slope and acceleration, directional indicators and trend-state classifications to provide additional information on the maturity and direction of each signal.

The output provides both an unrestricted ranking of the full universe and a filtered shortlist of assets meeting the specified trend criteria, creating a repeatable framework for identifying comparatively strong factor, regional and leveraged exposures among UK-listed instruments.

**Notes:** Where a factor index does not have an available UK-listed ETF counterpart, a proxy ETF is used instead. 'World' refers to Developed Markets only.
