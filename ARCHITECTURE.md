# Architecture

## Overview

Bottom Biter is a standalone, cross-platform application developed using C# and .NET 10.

The application follows Clean Architecture and the Model-View-ViewModel (MVVM) presentation pattern, emphasizing loose coupling, high cohesion, separation of concerns and dependency inversion.

Financial evaluation and data acquisition are performed locally without requiring a dedicated application server.

## Target Platforms

- Windows
- macOS
- Linux
- Android
- iOS

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | C# |
| Runtime | .NET 10 LTS |
| Graphical user interface | Avalonia |
| UI markup | XAML |
| Presentation pattern | MVVM |
| MVVM toolkit | CommunityToolkit.Mvvm |
| Database | SQLite |
| Database access | Microsoft.Data.Sqlite |
| Dependency injection | Microsoft.Extensions.DependencyInjection |
| Logging | Microsoft.Extensions.Logging |
| HTTP communication | HttpClient |
| JSON parsing | System.Text.Json |
| XML parsing | System.Xml.Linq |
| HTML parsing | AngleSharp |

## Solution Organization

```text
Bottom-Biter/
├── src/
│   ├── BottomBiter.Domain/
│   ├── BottomBiter.Application/
│   ├── BottomBiter.Infrastructure/
│   ├── BottomBiter.Presentation/
│   ├── BottomBiter.Desktop/
│   ├── BottomBiter.Android/
│   └── BottomBiter.iOS/
└── tests/
    ├── BottomBiter.Domain.Tests/
    ├── BottomBiter.Application.Tests/
    ├── BottomBiter.Infrastructure.Tests/
    └── BottomBiter.Presentation.Tests/
```

### Domain

Contains financial models, calculations and investment evaluation rules.

The Domain project shall remain independent of application orchestration, external data providers, persistence mechanisms and presentation technologies.

### Application

Contains application use cases, orchestration and abstractions for external dependencies.

Coordinates data acquisition, persistence and domain operations without depending on concrete infrastructure implementations.

### Infrastructure

Contains concrete implementations of external dependency abstractions, including:

- Financial data acquisition.
- Provider-specific response parsing and normalization.
- Local persistence.
- Database access and schema migrations.

### Presentation

Contains shared Avalonia views and ViewModels.

ViewModels coordinate user interaction through Application use cases. Presentation shall not duplicate financial evaluation logic or communicate directly with external data providers.

### Platform Projects

Desktop, Android and iOS projects provide platform-specific initialization, configuration, packaging and dependency composition.

Application functionality shall reside in shared projects wherever practical.

### Test Projects

Test projects correspond to their respective production layers.

Testing standards and development methodology are defined in [CONTRIBUTING.md](CONTRIBUTING.md).

## Dependency Boundaries

- Domain shall not depend on other application layers.
- Application may depend on Domain.
- Infrastructure may depend on Application and Domain.
- Presentation may depend on Application and Domain.
- Platform projects compose the required concrete implementations.

Dependencies shall not introduce circular references.

## Financial Data Acquisition

### Initial Data Providers

| Information | Provider |
|---|---|
| Stock identity | SEC EDGAR |
| Current stock price | Yahoo Finance |
| Historical stock prices | Yahoo Finance |
| Historical stock splits | Yahoo Finance |
| Insider activity | SEC EDGAR |
| Operating cash flow | SEC EDGAR |
| Capital expenditures | SEC EDGAR |
| Remaining unused share buyback authorization | SEC EDGAR |
| Debt and cash equivalents | SEC EDGAR |
| Next earnings announcement date | Yahoo Finance |

### Provider Abstraction

Data acquisition shall use capability-specific, provider-independent interfaces defined within Application.

Concrete provider implementations shall reside within Infrastructure.

Provider selection shall be managed through dependency injection.

Provider-specific identifiers, response formats and acquisition mechanisms shall remain encapsulated within Infrastructure wherever practical.

Financial models and evaluation logic shall remain independent of external data providers.

### Yahoo Finance

Yahoo Finance data shall be retrieved through a custom native C# implementation, using the following open-source projects as implementation references:

- YFSharp
- YFinance.NET
- yfinance

Applicable licensing and attribution requirements shall be observed when incorporating third-party code.

### SEC EDGAR

SEC EDGAR data shall be retrieved through a custom native C# implementation utilizing applicable SEC APIs and publicly accessible filings.

Acquisition shall comply with SEC fair access requirements.

### Shared Acquisition Infrastructure

Provider implementations shall reuse common communication, session management, response retrieval and parsing infrastructure where appropriate.

Redundant network requests shall be avoided.

## Persistence

SQLite shall provide local persistence.

Database access shall utilize direct, parameterized SQL through Microsoft.Data.Sqlite without an object-relational mapping framework.

Database schemas shall represent normalized, provider-independent financial information while retaining appropriate source provenance.

### Data Freshness

Current stock prices, current trading-session lows and upcoming earnings dates shall be refreshed when requested.

Completed historical daily lows and stock split events shall be persisted and updated incrementally.

Historical price records shall be reconciled when corrections or corporate actions affect their validity.

SEC EDGAR data shall utilize source-aware persistence. Previously acquired information may be reused when its underlying source remains current and unchanged.

Relevant source identifiers, reporting dates and extraction metadata shall be retained to support validation and reconciliation.

### User Data

User-managed watchlists shall persist locally between application sessions.

Cross-device synchronization is outside the current architectural scope.

### Evaluation Results

Financial evaluations shall be calculated on demand using the applicable financial data.

Evaluation results shall not be persistently stored.

## Financial Evaluation

Financial calculations and investment evaluation rules shall reside within Domain.

Evaluation logic shall be independent of data acquisition, persistence and presentation.

The Application layer shall coordinate evaluation operations and return the results required by Presentation.

## Architectural Evolution

Architectural abstractions and implementation details shall emerge through acceptance-criterion-driven test-driven development.

No speculative functionality or unnecessary extensibility shall be introduced.

Architectural decisions shall be revisited when established requirements or technical findings warrant a change.
