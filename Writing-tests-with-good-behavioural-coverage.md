## Table of Contents

- [Writing Tests with Good Behavioral Coverage](##writing-tests-with-good-behavioral-coverage)
- [Why is Behavioral Coverage Necessary?](#why-is-behavioral-coverage-necessary)
- [Writing Effective Tests](#writing-effective-tests)
  - [Understand the Requirements](#1-understanding-the-requirements)
  - [Writing Clear and Descriptive Test Cases](#2-writing-clear-and-descriptive-test-cases)
  - [Covering Different Scenarios](#3-covering-different-scenarios)
  - []()
- [How to use the code coverage tool?](#how-to-use-the-code-coverage-tool)
  - [Continuous Itegration Checks on Pull Request](#1-continuous-integration-checks-on-pull-requests)
    - [Understanding the CI Coverage Report](#11-understanding-the-ci-coverage-report)
  - [Local Command Line Interface Tools](#2-local-command-line-interface-cli-tools)
    - [Understanding the Html Reports](#21-understanding-the-ci-coverage-report)
- [Increasing Code Coverage Metrics](#increasing-code-coverage-metrics)
- [Limitations of the code coverage tool](#limitations-of-the-code-coverage-tool)

# Writing Tests with Good Behavioral Coverage

Writing tests with good behavioral coverage involves ensuring that your code is tested thoroughly to meet its requirements and behave correctly in various scenarios. This approach aims to verify not only that your code works but also that it handles different inputs and edge cases as expected.

# Why is Behavioral Coverage Necessary?

Behavioral coverage is crucial because it helps ensure that your code functions correctly under all expected conditions, not just the typical use cases. By covering various scenarios, you can:

- Detect Bugs Early: Identify and fix issues before they affect users.
- Improve Code Quality: Ensure that the code meets its requirements and handles edge cases.
- Maintain Robustness: Ensure that changes or additions to the codebase do not introduce new issues.

For more details on testing methodologies specific to Oppia Android, please refer to the Oppia Testing Wiki.

# Writing Effective Tests

## 1. Understanding the Requirements

Before writing tests thoroughly review documentation, user stories, or specifications for the functionality you're testing.
**Example:**
If you're testing a function that checks if a number is positive or negative, make sure it returns "Positive" for numbers greater than or equal to zero and "Negative" for numbers less than zero.

```
@Test
fun testCheckSign_forPositiveInput_returnsPositive() {
    assertEquals("Positive", checkSign(5))
}

@Test
fun testCheckNumber_forNegativeInput_returnsNegative() {
    assertEquals("Negative", checkSign(-3))
}
```

# 2. Writing Clear and Descriptive Test Cases

Each test case should:

- Clearly describe the scenario and expected outcome.
- Use descriptive names for your test methods.

Naming Convention:
```
testAction_withOneCondition_withSecondCondition_hasExpectedOutcome
```

Example:
```
testCheckSign_forPositiveInput_returnsPositive()
testCheckSign_forNegativeInput_returnsNegative()
testCheckSign_forZeroInput_returnsNeitherPositiveNorNegative()
```

## 3. Covering Different Scenarios

Ensure tests cover:

- Positive Cases: Valid inputs that should pass.
- Negative Cases: Invalid inputs or edge cases.
- Boundary Cases: Inputs at the edge of acceptable ranges.

```
@Test
fun testCheckSign_forZeroInput_returnsNeitherPositiveNorNegative() {
  assertEquals("Neither Positive Nor Negative", checkSign(0)) // Boundary value
}

@Test
fun testCheckSign_forPositiveBoundaryInput_returnsPositive() {
  assertEquals("Positive", checkSign(1)) // Just above the boundary value
}

@Test
fun testCheckSign_forNegativeBoundaryInput_returnsNegative() {
  assertEquals("Negative", checkSign(-1)) // Just below the boundary value
}
```


