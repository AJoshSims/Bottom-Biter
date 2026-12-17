# Bottom Biter

**A mobile application for identifying potential investment opportunities in stocks trading near historical lows.**

[MIT License](https://github.com/AJoshSims/Bottom-Biter/blob/main/LICENSE) · [Project Board](https://github.com/users/AJoshSims/projects/1) · [Product Backlog](https://github.com/AJoshSims/Bottom-Biter/issues)

## Motivation

A declining stock price can represent an investment opportunity. It can also represent a company in genuine financial distress.

Distinguishing between the two requires examining several financial indicators, often across multiple sources. Performing this evaluation manually is time-consuming, repetitive and difficult to scale.

Bottom Biter was conceived to automate a personal investment research strategy by bringing these indicators together into a single, transparent evaluation.

The application aims to answer a fundamental question:

> Is a company's stock becoming cheaper while its financial condition remains sufficiently sound to warrant further investigation?

## Investment criteria

A stock must satisfy all mandatory entry criteria to be considered worthy of further investigation.

### Insider activity

- Insider purchases must have occurred within the preceding two years.
- Qualifying purchases must have occurred at or above the current stock price.
- Each qualifying insider must demonstrate a minimum buying-to-selling ratio of 2:1, measured in dollars.
- Only SEC Form 4 transactions classified as purchases (P) or sales (S) are considered.
- At least the CEO, the CFO or two individual directors must satisfy the insider requirements.

### Free cash flow

Free cash flow must be positive in each of the two most recently reported quarters.

### Creditworthiness

| Criterion | Requirement |
|---|---|
| Credit rating | BBB− or higher |
| Current credit spread | Below 200 basis points |
| 20-trading-day credit spread trend | Steady or narrowing |
| 60-trading-day credit spread trend | Steady or narrowing |

Credit spread trends are calculated by comparing five-trading-day averages across each respective lookback period.

| Change | Classification |
|---|---|
| Less than −5 basis points | Narrowing |
| −5 to +5 basis points, inclusive | Steady |
| Greater than +5 basis points | Widening |

### Historical price proximity

The current stock price must be within 3% of either its 52-week or two-year intraday low.

### Supplemental statistics

The following information will accompany each evaluation to support further analysis.

- Authorized share repurchases
- Net debt, calculated as total debt less cash and cash equivalents
- Days until the next earnings announcement

## Roadmap

### Phase 1 — Evaluate

[Individual stock evaluation — #1](https://github.com/AJoshSims/Bottom-Biter/issues/1)

Enter a ticker symbol and receive a comprehensive evaluation of the company's investment worthiness, including every criterion, its underlying data and its individual result.

### Phase 2 — Track

[Watchlist management — #2](https://github.com/AJoshSims/Bottom-Biter/issues/2)

Maintain a persistent watchlist of stocks and refresh their evaluations on demand.

### Phase 3 — Discover

[Stock discovery — #3](https://github.com/AJoshSims/Bottom-Biter/issues/3)

Automatically identify stocks that satisfy the mandatory investment criteria across a defined universe of securities.

## Disclaimer

Bottom Biter is a personal investment research tool. The investment criteria reflect the author's individual strategy and have not been established as predictors of investment performance.

Nothing presented by this application constitutes financial advice or a recommendation to purchase or sell securities.

## License

Distributed under the [MIT License](https://github.com/AJoshSims/Bottom-Biter/blob/main/LICENSE).
