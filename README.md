# Bottom Biter

**A cross-platform application for identifying potential investment opportunities in stocks trading near historical lows.**

[Apache 2.0 License](https://github.com/AJoshSims/Bottom-Biter/blob/main/LICENSE) · [Project Board](https://github.com/users/AJoshSims/projects/1) · [Product Backlog](https://github.com/AJoshSims/Bottom-Biter/issues)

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

### Historical price proximity

The current stock price must be within 3% of either its 52-week or two-year intraday low.

### Supplemental statistics

The following information will accompany each evaluation to support further analysis.

- Remaining unused share buyback authorization
- Net debt, calculated as total debt less cash and cash equivalents
- Next earnings announcement date

## Roadmap

### Phase 1 — Evaluate

[Individual stock evaluation](https://github.com/AJoshSims/Bottom-Biter/milestone/1)

Enter a ticker symbol and receive a comprehensive evaluation of the company's investment worthiness, including every criterion, its underlying data and its individual result.

### Phase 2 — Track

[Watchlist management](https://github.com/AJoshSims/Bottom-Biter/milestone/2)

Maintain a persistent watchlist of stocks and refresh their evaluations on demand.

### Phase 3 — Discover

[Stock discovery](https://github.com/AJoshSims/Bottom-Biter/milestone/3)

Automatically identify stocks that satisfy the mandatory investment criteria across a defined universe of securities.

## Data sources

Bottom Biter initially targets the following data providers:

- [Yahoo Finance](https://finance.yahoo.com/)
- [SEC EDGAR](https://www.sec.gov/edgar)

## Target platforms

- Windows
- macOS
- Linux
- Android
- iOS

## Disclaimer

Bottom Biter is a personal investment research tool. The investment criteria reflect the author's individual strategy and have not been established as predictors of investment performance.

Nothing presented by this application constitutes financial advice or a recommendation to purchase or sell securities.

See the [full disclaimer](DISCLAIMER.md) for further information.

## License

Copyright 2026 Joshua Sims

Distributed under the [Apache License 2.0](https://github.com/AJoshSims/Bottom-Biter/blob/main/LICENSE).
