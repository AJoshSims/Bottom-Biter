# Contributing

## Development philosophy

Bottom Biter follows disciplined, requirements-driven test-driven development. Correctness, simplicity, maintainability, loose coupling and high cohesion are priorities.

Requirements are organized into milestones, epics, user stories and acceptance criteria. Tests establish the behavior required by acceptance criteria, and production implementation exists to satisfy those tests.

Every test must be traceable to an acceptance criterion. Every production behavior must be justified by a test. Helper methods may be exercised indirectly through the tests they serve. If an acceptance criterion is missing or unclear, refine the story before implementing behavior.

## Test-driven development

Follow Red–Green–Refactor for each small increment of behavior.

1. **Red:** Identify the acceptance criterion, write a focused test and execute it. Observe a failure for the expected reason.
2. **Green:** Write only the production code required to satisfy the test. Execute the test and relevant regression tests.
3. **Refactor:** Improve the design without changing behavior. Re-execute the tests to confirm that behavior remains unchanged.

Do not write implementation first and retrofit tests afterward.

## Code design

- Follow SOLID principles, especially single responsibility and dependency inversion.
- Favor highly cohesive methods with explicit dependencies.
- Prefer immutable data, pure functions and methods that do not mutate their arguments.
- Encapsulate implementation details and isolate side effects.
- Avoid duplication without introducing unnecessary abstractions.
- Apply YAGNI: do not implement capabilities that are not required.

## Testing

Testing uses xUnit and Avalonia Headless. Use descriptive names, independent and repeatable tests, controlled inputs and assertions on observable behavior.

Each test must contain inline comments immediately above its respective sections:

```csharp
// Arrange

// Act

// Assert
```

Use xUnit traits to identify the originating story and stable acceptance criterion. Test successful, boundary and failure behavior when required by the acceptance criteria. Use deterministic fixtures; distinguish live integration tests from deterministic tests. Reuse provider contract tests where warranted. Platform-specific functionality requiring a device should be verified with appropriate device tests.

## Code coverage

Use Coverlet for coverage collection and ReportGenerator for coverage reporting.

Once production implementation begins, the target is 100% line and branch coverage for each applicable production project. Any exclusion must be explicitly justified, documented and approved.

Do not write tests solely to increase coverage. Investigate uncovered code to determine whether a required test or acceptance criterion is missing, the code is unnecessary, or a legitimate exclusion applies. Full coverage alone does not demonstrate complete behavioral verification.

## Tooling and continuous integration

Use .editorconfig, dotnet format and built-in .NET analyzers. Centralize shared project configuration, compiler settings and package versions, and specify the SDK version.

GitHub Actions will build, test, collect and report coverage, and verify formatting and static analysis. Coverage enforcement applies once production implementation begins.

## Scaffolding

Scaffolding establishes the solution, projects, references, packages, configuration, documentation and tooling only. No application or test code is introduced during this phase. Remove generated sample code and avoid speculative models, interfaces, helpers and infrastructure. Temporary build limitations are acceptable if required to preserve this boundary.

Direct commits to main by the maintainer are permitted during scaffolding. Branching strategy and repository controls will be established after scaffolding and before feature development.

## Dependencies and licensing

Introduce dependencies only when justified by requirements or approved tooling. Respect third-party licenses and attribution requirements, and document applicable notices when third-party material is introduced.

Changes to established architectural decisions or engineering standards require explicit agreement and documentation.
