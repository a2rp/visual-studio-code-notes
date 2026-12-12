# Chapter 023: Testing Workflows and Test Discovery

## Learning goals

VS Code provides a Testing view where supported extensions can discover, run, debug, and report tests. This chapter explains the basic testing model, how to set up discovery, run tests at different levels, read results, debug a failing test, use coverage when available, and troubleshoot missing tests. VS Code is the editor interface; the test framework and language extension still define how tests are written and executed.

## 1. Tests and test frameworks

A test checks whether a unit of software behaves as expected. A unit test may verify one function; an integration test checks collaborating parts; an end-to-end test exercises a larger user workflow. Test frameworks provide assertions, setup/teardown, test discovery conventions, and runners. Examples include Jest/Vitest for JavaScript, pytest for Python, JUnit for Java, and xUnit or NUnit for .NET.

VS Code's built-in testing UI does not automatically understand every framework. Install the relevant language and testing extensions, install the project's test dependencies, and follow the framework's setup instructions. Some projects require a configuration file or a command-line test runner before tests appear in the UI.

## 2. Open the Testing view

Select the beaker icon in the Activity Bar or run **Testing: Focus on Test Explorer View** from the Command Palette. When an extension supports the project's framework, it discovers tests and displays them in a tree. The tree may include folders, files, suites, and individual tests. A play control beside a test can run just that item; controls higher in the tree can run a group.

Discovery can take time or wait for an extension to configure itself. Check the Testing output channel if the view is empty. The extension may report missing dependencies, invalid configuration, or a test naming pattern it did not recognize. A test that does not appear in the UI may still run from the terminal.

## 3. Write a first test

Consider a function that adds two numbers:

```js
export function add(a, b) {
  return a + b;
}
```

A Jest-style test might be:

```js
import { add } from "./math.js";

test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

The test has a descriptive name, performs an action, and asserts the expected result. Framework syntax differs, but the habit of writing a clear expectation applies broadly. Keep tests repeatable: they should not depend on a particular run order, a developer's machine, or live external services unless that is the explicit purpose of the test.

## 4. Run, rerun, and filter tests

Use the run control beside an item to run one test, a suite, or all discovered tests. Run a smaller set while iterating, then run the broader suite before committing. The terminal or Test Results panel shows output, duration, and failures. A result may be stale if the source changed after the run; rerun tests after edits.

Most frameworks also provide command-line filtering. For example, Jest can run tests matching a name pattern, while pytest can select tests by keyword. Use the framework's current documentation for exact flags. Running tests from the terminal is a useful fallback for extension setup issues and a reliable way to reproduce CI commands locally.

## 5. Read failures and diagnostics

A failed test usually includes the test name, expected value, actual value, and an error location. Start at the assertion, then inspect the code path and input. Do not change an assertion simply to make the test green unless the expected behavior itself was wrong. Verify the requirement first.

In the Testing view, selecting a result may open the relevant test or show a failure message. The editor can display inline test status or diagnostics. Compare the failure with the terminal output: the terminal may contain setup logs or stack frames that the concise test view omits.

A flaky test passes and fails without a relevant code change. Common causes include timing assumptions, shared mutable state, random data, external services, or tests that rely on order. Reproduce it repeatedly, isolate dependencies, and make the test deterministic rather than adding arbitrary delays.

## 6. Debug a test

Many test extensions provide a debug control beside tests. This starts the debugger with the test runner's configuration, so you can set breakpoints in production or test code and inspect values when the test runs. A general launch configuration may need a test-specific configuration or adapter support.

When a test fails:

1. Re-run only that test to confirm the failure.
2. Set a breakpoint before the failing operation.
3. Use the test view's debug action.
4. Inspect input values and the call stack.
5. Step through the behavior and compare it with the test's expectation.

If the breakpoint is not reached, confirm the test runner selected the expected test and that the debugger uses the correct interpreter, build output, or source maps.

## 7. Test coverage

Coverage tools show which code lines or branches ran during tests. Some extensions display coverage decorations in the editor or Testing view. Coverage is a clue about what has not been exercised, not proof of correctness. A test can execute every line yet make no meaningful assertion. Aim for tests of important behavior and edge cases, not a number alone.

To improve a test suite, identify distinct outcomes: valid input, boundary values, invalid input, and error handling. Keep tests understandable and focused. If a test only repeats implementation details, a harmless refactor may break it even though behavior is unchanged.

## 8. Configure tests and share a workflow

Test discovery settings are often stored in extension settings, framework configuration, or project files. Workspace settings may be shared, but avoid committing machine-specific paths. Put dependencies and supported test commands in the project's package manifest or documentation so teammates and CI can reproduce the same workflow.

If the project uses a task to run tests, keep the task command aligned with CI. This avoids a local-only command that developers cannot reproduce on the build server. Document prerequisites, environment variables, and test data sources. Never commit production credentials or real private data to make tests pass.

## Troubleshooting

### No tests appear

Check that the framework and VS Code extension are installed, dependencies are installed, and the project is open at the correct root. Inspect the Testing output channel and run the test command in a terminal to separate discovery from test-runner problems.

### Tests run but do not show results in VS Code

The extension may not support the runner or its current configuration. Update or configure the adapter according to its documentation. Confirm the command exits and produces the expected output outside the UI.

### The test works locally but fails in CI

Compare runtime versions, environment variables, operating systems, filesystem casing, time zones, and network assumptions. Run the same CI command locally where possible and avoid relying on uncommitted files or local services.

### A test passes alone but fails with the full suite

Look for shared state, order dependence, reused temporary files, global mocks, or resource limits. Ensure setup and cleanup are correctly scoped and that test data has unique names.

## Exercises

1. Add one unit test for `add` that checks positive numbers.
2. Add a second test for zero and a third for negative values.
3. Run one test, then run the full test suite from VS Code.
4. Intentionally change the expected answer in one test, run it, and locate the failure message. Restore the correct expectation afterward.
5. Inspect coverage if your framework supports it. Identify a behavior not tested; do not treat the coverage percentage as the goal by itself.

## Exercise answers

1. A Jest-style test is `expect(add(2, 3)).toBe(5)`. It should have a descriptive test name such as “adds positive numbers.”
2. Examples: `expect(add(0, 4)).toBe(4)` and `expect(add(-2, 3)).toBe(1)`. The important part is asserting behavior for each meaningful input class.
3. Use the play control beside the individual test, then the suite or folder control. You can also run the project's documented command in the integrated terminal.
4. The test result should show a mismatch between expected and received values, with a file and line. Restore the expected result based on the intended function behavior.
5. Answers depend on coverage output. Find an untested branch or boundary and add a behavior-based test. Do not add meaningless assertions just to raise a percentage.

## Challenge: test a discount function

Write a function `applyDiscount(price, percent)` that returns the discounted price. Define and document the valid input range. Add tests for a typical discount, zero percent, full discount, and invalid input. Run each test and the complete suite. If your framework integrates with VS Code, inspect the tests in the Testing view and debug one failure.

### Challenge solution

One design rejects negative prices and percentages outside 0–100. Example:

```js
export function applyDiscount(price, percent) {
  if (price < 0 || percent < 0 || percent > 100) {
    throw new RangeError("Price or discount is out of range");
  }
  return price * (1 - percent / 100);
}
```

Tests should verify `applyDiscount(80, 25)` returns `60`, zero percent returns the original price, and 100 percent returns zero. Invalid inputs should assert that a `RangeError` is thrown. Exact rounding rules should be part of the contract; if currency rounding is required, specify decimal behavior and test it explicitly. Run the project's real test command and keep the assertions focused on the documented behavior.

## Key takeaways

- VS Code's Testing view depends on framework and extension support.
- Run focused tests while iterating and the full suite before sharing changes.
- Read the assertion and runner output before changing code or expectations.
- Debugging and coverage can help investigate tests, but neither replaces meaningful assertions.
- Keep local and CI workflows reproducible and keep sensitive data out of test fixtures.

## References

- [Testing in Visual Studio Code](https://code.visualstudio.com/docs/debugtest/testing)
- [Debug code with Visual Studio Code](https://code.visualstudio.com/docs/debugtest/debugging)
- [Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/debugtest/tasks)
- [Jest documentation](https://jestjs.io/docs/getting-started)
- [pytest documentation](https://docs.pytest.org/en/stable/)
