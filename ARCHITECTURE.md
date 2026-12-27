# Architecture

## Overview

Bottom Biter is a standalone cross-platform application built with C# and .NET 10. Data acquisition, persistence and evaluation occur locally on the user's device. No application server is required.

The architecture follows clean architecture principles and the Model-View-ViewModel (MVVM) pattern. Loose coupling, high cohesion, separation of concerns and dependency inversion guide architectural decisions.

Target platforms are Windows, macOS, Linux, Android and iOS.

## Technology stack

| Concern | Technology |
|---|---|
| Language and runtime | C# / .NET 10 |
| User interface | Avalonia / XAML |
| MVVM | CommunityToolkit.Mvvm |
| Local persistence | SQLite / Microsoft.Data.Sqlite |
| Data access | Direct parameterized SQL |
| Dependency injection | Microsoft.Extensions.DependencyInjection |
| Logging | Microsoft.Extensions.Logging |
| HTTP | HttpClient |
| JSON | System.Text.Json |
| XML | System.Xml.Linq |
| HTML | AngleSharp |

## Solution structure

```
src/
  BottomBiter.Domain/
  BottomBiter.Application/
  BottomBiter.Infrastructure/
  BottomBiter.Presentation/
  BottomBiter.Desktop/
  BottomBiter.Android/
  BottomBiter.iOS/
tests/
  BottomBiter.Domain.Tests/
  BottomBiter.Application.Tests/
  BottomBiter.Infrastructure.Tests/
  BottomBiter.Presentation.Tests/
```

### Domain

Contains financial models, calculations and investment evaluation rules. The domain does not depend on external providers, persistence, platform-specific facilities or the presentation layer.

### Application

Coordinates use cases and declares the interfaces required to acquire and persist data. It depends on the domain, not infrastructure implementations.

### Infrastructure

Implements data acquisition, parsing, normalization, local persistence and database migrations. Provider-specific details are contained within this layer.

### Presentation

Contains shared Avalonia views and view models. Presentation invokes application use cases and displays their results. It does not communicate directly with external providers or duplicate evaluation logic.

### Platform projects

Desktop, Android and iOS are platform-specific entry points and composition roots. They compose the application and configure its dependencies.

## Dependency direction

- Domain has no dependencies on other application projects.
- Application depends on Domain.
- Infrastructure depends on Application and, where necessary, Domain.
- Presentation depends on Application and, where necessary, Domain.
- Platform projects compose the layers.
- Circular dependencies are prohibited.

## Data acquisition

| Data | Initial provider |
|---|---|
| Stock identity | SEC EDGAR |
| Current price | Yahoo Finance |
| Historical intraday lows and stock splits | Yahoo Finance |
| Insider transactions | SEC EDGAR |
| Operating cash flow and capital expenditures | SEC EDGAR |
| Remaining unused share repurchase authorization | SEC EDGAR |
| Debt and cash and cash equivalents | SEC EDGAR |
| Next earnings announcement date | Yahoo Finance |

Application-layer interfaces represent specific data acquisition capabilities independently of providers. Infrastructure implements these interfaces. Provider selection occurs through dependency injection.

Provider-specific identifiers, formats and response structures remain encapsulated in infrastructure wherever practical. Shared HTTP and session facilities may be used to avoid redundant requests where justified.

Yahoo Finance acquisition will be implemented in C#, using YFSharp, YFinance.NET and yfinance as references, subject to applicable licensing and attribution requirements. SEC EDGAR acquisition will use official APIs and publicly accessible filings, observing SEC fair access requirements.

## Persistence and freshness

SQLite is the local database. Direct parameterized SQL is used instead of an ORM.

- Current prices, current-session lows and next earnings announcement dates are retrieved on demand.
- Completed historical daily lows and stock split information may be stored and retrieved incrementally. Historical information must account for corrections and corporate actions.
- SEC-derived data may be reused when the authoritative source is unchanged. New or amended filings must be considered before reusing previously extracted information.
- Stored data retains relevant source identifiers, reporting dates and extraction metadata to support provenance and freshness decisions.
- Watchlists are persisted locally. Cross-device synchronization is not part of the standalone architecture.
- Evaluation results are calculated on demand rather than persisted.

## Evaluation

The application coordinates retrieval of required data. Domain rules determine whether each mandatory criterion is satisfied. The presentation layer displays the evaluation and its underlying data, alongside supplemental statistics.

## Architectural evolution

Architecture and implementation emerge through acceptance-criterion-driven test-driven development. No speculative implementations, interfaces or abstractions are introduced merely to anticipate future requirements.
