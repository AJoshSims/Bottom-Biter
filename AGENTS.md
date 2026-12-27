# Agent instructions

## Non-negotiable development rules

1. No test shall exist that does not directly reflect an acceptance criterion of a user story.
2. No production behavior shall exist that is not required to satisfy an acceptance-criterion-driven test.
3. Tests must always precede production implementation.
4. A test must be executed and observed to fail for the expected reason before implementing the behavior it requires.
5. Perform one Red–Green–Refactor cycle at a time.
6. Write only the minimum production code necessary to satisfy the current test while preserving already satisfied tests.
7. Helper methods and supporting implementation may exist only insofar as they serve existing tests.
8. Do not introduce speculative functionality.

These rules are mandatory. Apparent simplicity, urgency, convenience or efficiency do not justify exceptions.

## Governing documents

Read and follow the following documents before development:

- [README.md](README.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [DISCLAIMER.md](DISCLAIMER.md)

Raise any conflict or ambiguity before performing affected work.

## Scope and requirements

Work only on explicitly authorized scope. Identify the user story and acceptance criterion being addressed and consult the authoritative requirement. Do not invent requirements, broaden scope, reinterpret acceptance criteria to suit an implementation, or anticipate future stories.

If a behavior appears necessary but is not supported by an acceptance criterion, stop and seek clarification or refinement before writing a test or production code for it.

## Before each cycle

Identify:

- The user story and specific acceptance criterion.
- The smallest meaningful behavior to implement.
- The expected observable result.
- The existing test baseline.

Do not begin a new cycle until the current cycle is complete.

## Red

Write one focused test directly reflecting the selected acceptance criterion. Execute it and observe the failure. Confirm that the failure occurs for the expected reason.

An initial compilation failure caused by a missing type or member needed by the new test may constitute an initial Red. Introduce only the minimum structure necessary to permit compilation, then execute the test and observe the expected behavioral failure wherever applicable.

Unrelated compilation errors, environmental problems, dependency failures or incorrect configuration do not constitute a valid Red.

If a new test passes immediately, establish why. If the behavior already exists, do not add redundant production code. Do not manufacture a failure merely to complete the cycle.

Do not proceed to Green until a valid Red has been observed.

## Green

Introduce only the production code required to make the current test pass, while retaining the behavior established by existing tests.

- Do not implement future criteria or additional behavior.
- Do not add speculative validation, error handling, abstractions, dependencies or methods.
- Do not hard-code test-specific results in place of the required behavior.
- Do not modify expected results or weaken assertions to make an implementation pass.
- Do not begin addressing another acceptance criterion before completing the current cycle.

Execute the new test and applicable regression tests. Stop expanding implementation once the tests pass.

## Refactor

Refactor only when the applicable tests are green. Improve cohesion, readability, duplication and dependency boundaries without changing externally observable behavior.

Re-execute the relevant tests after every meaningful refactoring change.

Any new behavior requires a separate Red–Green–Refactor cycle traceable to an acceptance criterion. Refactoring must not be used as a means of introducing untested functionality.

## Repetition

Repeat the cycle one focused behavior at a time. Parameterized tests may exercise multiple input cases of the same behavior when justified by the acceptance criterion.

## Defect correction

Identify the acceptance criterion violated by a defect. If the required behavior is not adequately specified, refine the criterion before proceeding.

Write a regression test that reproduces the defect, execute it and observe its expected failure. Make the minimum correction necessary, verify the new and existing tests, and refactor as appropriate.

## Test standards

- Use xUnit and Avalonia Headless where applicable.
- Use test traits identifying the user story and stable acceptance criterion.
- Use descriptive test names and assert observable behavior.
- Write deterministic, repeatable and independent tests with controlled fixtures. Separate tests requiring live external providers from deterministic tests.
- Every test must contain inline `// Arrange`, `// Act` and `// Assert` comments immediately above their corresponding sections. Do not omit any of these comments.

## Test integrity

Never:

- Disable, skip or remove a test merely to obtain a passing result.
- Weaken an assertion or alter an expected result without justification from the acceptance criterion.
- Write superficial, trivial or placeholder tests.
- Write tests solely to improve coverage metrics.
- Mock the behavior that the test is intended to verify.
- Claim that unexecuted tests pass.

Legitimate test corrections must be justified by the acceptance criterion and preserve meaningful verification.

## Coverage

Use Coverlet and ReportGenerator. Once production implementation begins, maintain 100% line and branch coverage independently for every applicable production project.

Coverage exclusions must be deliberate, documented, justified and approved by the maintainer. Do not exclude handwritten code merely because it is difficult to test.

For uncovered code, determine whether:

- A required test is missing.
- An acceptance criterion is missing or insufficient.
- Production code is unnecessary.
- A legitimate coverage exclusion applies.

Do not manipulate tests, coverage configuration or implementation to create misleading coverage results. Full coverage is not proof that every required behavior has been verified.

## Design discipline

- Respect single responsibility, high cohesion and loose coupling.
- Prefer immutable data and methods that do not mutate their arguments.
- Prefer pure functions where appropriate and isolate side effects.
- Make dependencies explicit.
- Keep provider-specific details within infrastructure and use provider-neutral models and interfaces at application boundaries.
- Do not duplicate evaluation logic in presentation.
- Introduce abstractions only when justified; prefer the simplest satisfactory design.

Supporting methods may be indirectly covered by tests of the behavior they serve. Do not write tests for helper methods independently unless the test itself directly reflects an acceptance criterion.

## Scaffolding

Scaffolding is limited to establishing solution and project structure, project references, approved package dependencies, configuration, documentation and tooling.

Do not write application or test code during scaffolding. Remove generated sample implementations and sample tests. Do not create placeholder implementations, application entry-point implementations, interfaces, domain models, view models, XAML views, database schemas, repositories, demonstrations or placeholder tests.

Temporary build failures caused by the intentional absence of application or test code do not justify violating this rule.

Direct commits to main by the maintainer are permitted during scaffolding. Branching strategy and controls will be established following scaffolding and before feature development.

## Repository operations

- Preserve unrelated existing changes.
- Do not modify unrelated files or requirements.
- Do not create commits.
- Do not push commits.
- Do not merge branches or pull requests.
- Do not perform destructive repository operations without explicit authorization.
- Do not change established architectural decisions, engineering standards or dependencies without approval.
- Observe applicable third-party licensing and attribution requirements.

The project maintainer retains exclusive responsibility for committing changes.

## Verification and reporting

Maintain an accurate record of each Red–Green–Refactor cycle.

| Item | Record |
|---|---|
| Requirement | User story and acceptance criterion |
| Red | Test introduced and observed failure |
| Green | Implementation and observed passing result |
| Refactor | Design improvements, if any |
| Regression | Actual regression test results |
| Coverage | Actual applicable coverage results |

Before reporting work complete:

- Verify that changes remain within the authorized scope.
- Execute applicable tests and verification tooling.
- Review production changes for unnecessary implementation.
- Confirm traceability between acceptance criteria, tests and implementation.
- Identify anything that could not be verified.
- Disclose relevant issues, assumptions and limitations.

If the environment prevents required testing or verification, stop the affected implementation and report the blocker. Do not assume results or represent unverified work as verified.

## Preservation of engineering standards

Agents shall not independently relax, reinterpret or circumvent these engineering standards to accelerate development. Raise any conflict or proposed change with the maintainer before carrying out affected work.
