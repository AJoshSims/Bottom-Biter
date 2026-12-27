# Agent Instructions

## Non-Negotiable Development Rules

Bottom Biter is developed exclusively through disciplined, acceptance-criterion-driven test-driven development (TDD).

The following rules are mandatory throughout development.

1. No test shall exist without justification from an established acceptance criterion.
2. No production behavior shall exist without justification from an automated test.
3. Tests shall always precede the production implementation they require.
4. A newly written test shall be executed and observed failing for the expected reason before its corresponding production implementation begins.
5. Development shall proceed through one Red–Green–Refactor cycle at a time.
6. Only the minimum production implementation necessary to satisfy the current failing test shall be written.
7. Supporting methods, infrastructure and abstractions shall exist only insofar as they contribute to satisfying established tests.
8. No speculative functionality shall be introduced.

These rules apply regardless of the perceived simplicity, obviousness or urgency of a task.

Convenience, efficiency, time constraints and familiarity with the anticipated solution do not justify deviation.

## Governing Documentation

Before undertaking development activity, read and comply with the following documents.

- [README.md](README.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [DISCLAIMER.md](DISCLAIMER.md)

Raise conflicts, ambiguities and proposed deviations with the project maintainer before proceeding with affected work.

## Requirements and Scope

- Work only on explicitly authorized tasks.
- Identify the applicable GitHub user story and acceptance criterion before writing a test.
- Read the current acceptance criteria directly from the authoritative requirements source.
- Do not invent requirements, acceptance criteria or expected behavior.
- Do not expand the authorized scope.
- Raise missing, incomplete, contradictory or ambiguous acceptance criteria before proceeding with affected implementation.
- Do not modify acceptance criteria to accommodate an implementation.
- Do not introduce functionality in anticipation of future user stories.

## Mandatory TDD Workflow

### Before Each Cycle

1. Identify the specific user story and acceptance criterion being addressed.
2. Identify the smallest meaningful behavior that remains unverified.
3. Establish the expected result from the acceptance criterion.
4. Verify the applicable existing test baseline.

### Red

1. Write one focused automated test for the selected behavior.
2. Execute the test before writing corresponding production code.
3. Observe the failure.
4. Verify that the failure occurs for the expected reason.

A compilation failure caused by a missing production type or member may constitute the initial Red state. Introduce only the minimum structure necessary to compile the test, then execute it again to establish the expected behavioral failure wherever applicable.

Unrelated compilation errors, environmental failures, unavailable dependencies and incorrect test configuration do not constitute a valid Red state.

If the test passes immediately, investigate why. Do not introduce unnecessary production code or artificially manufacture a failure.

Do not proceed to Green without establishing a valid Red state for new behavior.

### Green

1. Write the minimum production code necessary to satisfy the current failing test.
2. Execute the test and verify that it passes.
3. Execute the applicable regression tests and verify that previously passing tests remain passing.

During Green, do not:

- Implement behavior intended for subsequent tests.
- Introduce speculative validation or error handling.
- Introduce unnecessary abstractions or dependencies.
- Implement additional methods simply because they may be useful later.
- Hardcode test-specific results to circumvent the required behavior.
- Modify expected results to accommodate incorrect production behavior.
- Weaken assertions to obtain a passing result.
- Begin implementing another acceptance criterion.

Once the current behavior is satisfied and applicable tests pass, stop expanding the implementation.

### Refactor

Refactoring may begin only from a passing test state.

- Improve cohesion, readability and maintainability.
- Extract supporting methods where appropriate.
- Eliminate meaningful duplication.
- Simplify unnecessary complexity.
- Improve dependency boundaries.
- Preserve established externally observable behavior.
- Execute applicable tests after each meaningful refactoring.

Refactoring shall not introduce new production behavior.

If an improvement requires new behavior, return to the Red phase with an acceptance-criterion-derived test.

### Repeat

Complete the current Red–Green–Refactor cycle before beginning the next.

Do not batch unrelated failing tests or implement an entire feature in anticipation of future tests.

Parameterized tests are permitted when their cases verify the same established behavior.

## Defect Correction

Defect corrections shall follow the same TDD discipline as new functionality.

1. Identify the violated acceptance criterion.
2. Establish or refine the acceptance criterion if necessary.
3. Write a regression test that reproduces the defect.
4. Execute the test and observe the expected failure.
5. Correct the defect using the minimum necessary implementation.
6. Verify the correction and execute applicable regression tests.
7. Refactor where appropriate.

Do not correct a defect before establishing a reproducing test.

## Testing Standards

- Use xUnit for automated testing.
- Use Avalonia Headless for applicable GUI testing.
- Associate every test with its user story and acceptance criterion using xUnit traits.
- Use descriptive test names that communicate the verified behavior.
- Maintain independent, deterministic and repeatable tests wherever practical.
- Verify observable behavior without unnecessarily coupling tests to implementation details.
- Use controlled fixtures for external financial data where appropriate.
- Distinguish live integration tests from deterministic tests.

Every test shall explicitly identify all three sections using the following inline comments.

```csharp
// Arrange

// Act

// Assert
```

Place each comment immediately above its corresponding section.

Do not omit these comments because a test is short or straightforward.

### Test Integrity

Never:

- Disable, skip or remove a test merely to obtain a passing test suite.
- Weaken assertions to accommodate defective production code.
- Change expected results without an established requirements-based justification.
- Replace meaningful assertions with superficial assertions.
- Introduce tests solely to increase coverage.
- Introduce placeholder or deliberately trivial tests.
- Mock the behavior under test.
- Represent an unexecuted test as passing.

Legitimate corrections to erroneous tests shall be justified against their acceptance criteria.

## Code Coverage

Use Coverlet for coverage collection and ReportGenerator for reporting.

Maintain the following coverage requirements independently for each applicable production project.

| Metric | Requirement |
|---|---:|
| Line coverage | 100% |
| Branch coverage | 100% |

Coverage requirements apply once production implementation begins.

Every deliberate coverage exclusion requires documented justification and maintainer approval.

Do not exclude handwritten code merely because it is difficult to test.

When uncovered production code is identified, determine whether:

- An established acceptance criterion is inadequately tested.
- An acceptance criterion is missing or incomplete.
- The production code is unnecessary.
- A legitimate coverage exclusion warrants consideration.

Never introduce unjustified tests or manipulate coverage configuration to satisfy coverage thresholds.

Complete code coverage does not establish complete behavioral verification.

## Software Design

- Respect established Clean Architecture and MVVM boundaries.
- Maintain loose coupling and high cohesion.
- Apply single-responsibility principles to methods and components.
- Prefer immutable data structures.
- Prefer returning results over mutating supplied arguments.
- Prefer pure functions for financial calculations.
- Isolate necessary side effects.
- Make dependencies explicit.
- Encapsulate implementation details.
- Keep financial models and evaluation logic independent of external providers.
- Keep provider-specific implementation details within Infrastructure.
- Avoid duplicating financial evaluation logic within Presentation.
- Introduce abstractions when justified by established requirements and tests.
- Favor simplicity over speculative extensibility.

Supporting methods do not require dedicated tests when their behavior is adequately exercised through acceptance-criterion-derived tests.

## Scaffolding

During scaffolding, authorized work is limited to:

- Solution and project structure.
- Project references.
- Package dependencies.
- Configuration.
- Repository documentation.
- Development and verification tooling.

Do not write application or test code during scaffolding.

Remove sample application code and tests generated by project templates.

Do not introduce:

- Placeholder implementations.
- Application entry point implementations.
- Application interfaces.
- Domain models.
- ViewModels.
- XAML views.
- Database schemas or repositories.
- Demonstration functionality.
- Placeholder tests.

Temporary build limitations resulting from the absence of application code do not justify violating these restrictions.

Direct commits to `main` by the maintainer are permitted during scaffolding.

Branching strategy and repository controls shall be established after scaffolding is complete and before feature development begins.

## Repository Operations

- Preserve unrelated existing changes.
- Do not modify unrelated files or requirements.
- Do not create commits.
- Do not push commits.
- Do not merge branches or pull requests.
- Do not perform destructive repository operations without explicit authorization.
- Do not change established architectural decisions, engineering standards or dependencies without approval.
- Observe applicable third-party licensing and attribution requirements.

The project maintainer retains exclusive responsibility for committing changes.

## Verification and Reporting

Maintain an accurate record of each completed TDD cycle.

Report the following information when completing development work.

| Phase | Required evidence |
|---|---|
| Requirement | User story and acceptance criterion |
| Red | Test introduced and observed failure |
| Green | Implementation introduced and observed passing result |
| Refactor | Structural improvements, if any |
| Regression | Actual regression test results |
| Coverage | Actual applicable coverage results |

Before reporting a task as complete:

- Verify that the authorized scope has been satisfied.
- Execute applicable tests and verification tooling.
- Review introduced production code for unnecessary behavior.
- Confirm requirements traceability.
- Identify verification that could not be performed.
- Disclose unresolved issues, assumptions and limitations.

If the execution environment prevents required testing, stop affected implementation and report the blocker.

Never proceed on the assumption that an unexecuted test would pass or fail.

Never represent incomplete or unverified work as complete.

## Preservation of Development Discipline

The agent shall not independently relax, reinterpret or circumvent these engineering standards to accelerate development.

If an instruction appears to conflict with the established development methodology, explicitly raise the conflict with the project maintainer before proceeding with affected work.
