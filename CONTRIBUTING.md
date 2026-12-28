# Contributing

## Development Philosophy

Bottom Biter shall be developed through disciplined, requirements-driven test-driven development (TDD).

Development shall prioritize correctness, simplicity, maintainability, loose coupling and high cohesion.

## Requirements Traceability

Development shall follow the established requirements hierarchy:

1. Milestone
2. Epic
3. User story
4. Acceptance criteria
5. Tests
6. Implementation

Every test shall trace back to at least one established acceptance criterion.

Every production behavior shall be justified by one or more tests.

Supporting methods, abstractions and infrastructure shall exist only insofar as they contribute to satisfying established requirements. Such components do not necessarily require dedicated tests when their behavior is adequately exercised through other tests.

When a missing or incomplete requirement is identified, the applicable acceptance criteria shall be established or refined before implementation.

### Acceptance Criterion Identifiers

In each GitHub user story, prefix every bullet under `Acceptance criteria` with a permanent identifier in the form `**AC-001** —`. The issue number and identifier together uniquely identify a criterion, for example `#13/AC-003`.

- Start each story at `AC-001` and assign identifiers in the original list order.
- Give each new criterion the next unused number in that story, regardless of where it appears in the list.
- Keep the identifier when reordering a criterion or refining its wording without changing the required behavior.
- Retire the old identifier and assign a new one when the requirement changes substantially. Never reuse a retired identifier.

## Test-Driven Development

All production implementation shall follow the Red–Green–Refactor cycle.

### Red

- Identify the acceptance criterion being addressed.
- Write a test that verifies the required behavior.
- Execute the test and observe that it fails for the expected reason.

### Green

- Write only the production code necessary to satisfy the test.
- Execute the test and verify that it passes.
- Ensure that previously passing tests remain passing.

### Refactor

- Improve the implementation's structure, readability and maintainability.
- Eliminate unnecessary duplication and complexity.
- Preserve established behavior.
- Execute the applicable tests and verify that they remain passing.

Production code shall not precede its corresponding tests.

Tests shall not be retrofitted around an existing implementation as a substitute for TDD.

## Software Design

Development shall adhere to the following principles:

- SOLID design principles.
- Loose coupling and high cohesion.
- Separation of concerns.
- Explicit dependencies.
- Single-responsibility methods and components.
- Encapsulation of implementation details.
- Immutability where practical.
- Non-mutating method arguments wherever practical.
- Pure functions for financial calculations.
- Isolation of necessary side effects.
- Elimination of unnecessary duplication.
- Simplicity over speculative extensibility.

Methods shall perform cohesive, clearly defined responsibilities.

Methods should return results rather than mutate their arguments wherever practical.

No functionality shall be implemented solely in anticipation of hypothetical future requirements.

Architectural boundaries shall conform to [ARCHITECTURE.md](ARCHITECTURE.md).

## Testing

### Testing Tools

| Purpose | Tool |
|---|---|
| Automated testing | xUnit |
| Graphical user interface testing | Avalonia Headless |
| Code coverage | Coverlet |
| Coverage reporting | ReportGenerator |

### Test Structure

Every test shall follow the Arrange–Act–Assert pattern.

Each section shall be explicitly identified by its corresponding inline comment:

```csharp
// Arrange

// Act

// Assert
```

Tests shall use descriptive names that communicate the behavior being verified.

### Test Quality

Tests shall be:

- Derived from established acceptance criteria.
- Independent and repeatable.
- Deterministic wherever practical.
- Readable and maintainable.
- Focused on required behavior rather than unnecessary implementation details.

Successful behavior, boundary conditions and failure conditions shall be verified as applicable to the acceptance criteria.

External financial data shall be represented through deterministic test fixtures where appropriate.

Live external provider integration tests shall be distinguished from deterministic tests.

Reusable contract tests shall verify that data provider implementations satisfy their established contracts.

Platform-specific behavior that cannot adequately be verified through headless testing shall be verified on applicable target platforms.

### Test Traceability

Tests shall identify the user story and acceptance criteria they verify using xUnit traits.

Use the GitHub issue number without the `#` prefix for the `UserStory` trait and the permanent identifier for each `AcceptanceCriterion` trait. For example, a test verifying `#13/AC-003` uses `[Trait("UserStory", "13")]` and `[Trait("AcceptanceCriterion", "AC-003")]`.

## Code Coverage

Code coverage shall be measured using Coverlet and reported using ReportGenerator.

All handwritten production code shall target:

- 100% line coverage.
- 100% branch coverage.

Coverage shall be measured and enforced independently for each applicable production project.

Every coverage exclusion shall be explicitly justified and documented.

Code shall not be excluded merely because it is difficult to test.

Automated tests shall not be written solely to increase coverage metrics.

Uncovered production code shall prompt an investigation to determine whether:

- An existing acceptance criterion is inadequately tested.
- An acceptance criterion is missing or incomplete.
- The production code is unnecessary and should be removed.

Achieving 100% code coverage shall not be considered sufficient evidence that all acceptance criteria are adequately verified.

Coverage enforcement shall become applicable once production implementation begins.

## Code Quality and Tooling

The development environment shall utilize:

- .editorconfig for consistent formatting and code style.
- dotnet format for formatting verification.
- Built-in .NET analyzers for static analysis.
- Centralized compiler and project configuration.
- Centralized NuGet package version management.
- Explicit .NET SDK version configuration.

## Continuous Integration

GitHub Actions shall provide automated verification of applicable changes.

Once production implementation begins, continuous integration shall verify:

- Successful dependency restoration and compilation.
- Successful execution of applicable automated tests.
- Compliance with code coverage requirements.
- Compliance with configured formatting and static analysis requirements.

Test and coverage reports shall be made available for inspection.

## Scaffolding

Scaffolding shall be limited to establishing:

- Solution and project structure.
- Project references.
- Package dependencies.
- Configuration.
- Repository documentation.
- Development and verification tooling.

No application or test code shall be written during scaffolding.

Sample code and tests generated by project templates shall be removed.

No production implementation, including interfaces, models, helper methods or infrastructure components, shall be introduced in anticipation of future requirements.

Temporary build limitations resulting from the absence of production code shall not justify introducing placeholder implementations.

Direct commits to the main branch are permitted during scaffolding.

Following scaffolding, implementation shall emerge through acceptance-criterion-driven TDD.

### Verifying the scaffold

Use the SDK pinned in [global.json](global.json). From the repository root, the following Bash commands build the four shared libraries through their test projects and check xUnit discovery.

```bash
dotnet sln BottomBiter.slnx list
dotnet tool restore
for project in tests/*/*.csproj; do
    dotnet build "$project" --configuration Release
    dotnet test "$project" --configuration Release --no-build --list-tests
done
```

During scaffolding the test assemblies are empty. Discovery verifies the runner setup. Test results and coverage become meaningful once implementation begins.

The [verification workflow](.github/workflows/verification.yml) also checks formatting and restores platform dependencies separately. The desktop executable has no entry point yet. Android targets API 36 with a minimum of API 23. Restore the iOS project on macOS with the .NET iOS workload. A solution-wide restore on Linux cannot resolve that workload.

## Third-Party Software

Applicable third-party licensing and attribution requirements shall be observed.

Third-party dependencies shall be introduced only when justified by established requirements or approved development tooling needs.

Applicable [third-party notices](THIRD-PARTY-NOTICES.md) shall be maintained as dependencies and externally sourced code are introduced.

## Architectural and Engineering Changes

Changes to established architectural decisions, engineering standards or development methodology shall be explicitly agreed upon and reflected in the applicable project documentation.
