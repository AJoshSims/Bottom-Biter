# Third-party notices

Bottom Biter references the following packages. Their versions are recorded in [Directory.Packages.props](Directory.Packages.props) and the [local tool manifest](.config/dotnet-tools.json).

| Component | Packages | License |
|---|---|---|
| [Avalonia](https://github.com/AvaloniaUI/Avalonia) | Avalonia, Avalonia.Desktop, Avalonia.Android, Avalonia.iOS, Avalonia.Headless.XUnit | MIT |
| [CommunityToolkit](https://github.com/CommunityToolkit/dotnet) | CommunityToolkit.Mvvm | MIT |
| [AngleSharp](https://github.com/AngleSharp/AngleSharp) | AngleSharp | MIT |
| [Microsoft.Data.Sqlite](https://github.com/dotnet/efcore) | Microsoft.Data.Sqlite | MIT |
| [.NET extensions](https://github.com/dotnet/runtime) | Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Logging | MIT |
| [VSTest](https://github.com/microsoft/vstest) | Microsoft.NET.Test.Sdk | MIT |
| [Coverlet](https://github.com/coverlet-coverage/coverlet) | coverlet.msbuild | MIT |
| [xUnit.net](https://github.com/xunit/xunit) | xunit.v3.mtp-off | Apache-2.0 |
| [xUnit.net VSTest adapter](https://github.com/xunit/visualstudio.xunit) | xunit.runner.visualstudio | Apache-2.0 |
| [ReportGenerator](https://github.com/danielpalme/ReportGenerator) | dotnet-reportgenerator-globaltool | Apache-2.0 |

These references do not bundle the packages in the source tree. For each binary distribution, review the resolved dependencies and include the applicable copyright notices, license texts and third-party notices from the shipped components. These include native libraries such as Skia, HarfBuzz, SQLite and ANGLE where present.
