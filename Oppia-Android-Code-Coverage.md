## Table of Contents

- [Overview](#overview)
- [Understanding Code Coverage](#understanding-code-coverage)
- [Why is Code Coverage Important?](#why-is-code-coverage-important)
- [How to use the code coverage tool?](#how-to-use-the-code-coverage-tool)
  - [CI-Pull Request Environment](#1-continuous-integration-checks-on-pull-requests)
    - [1.1 Understanding the CI Coverage Report](#understanding-the-ci-coverage-report)
  - [Local Development Environment](#local-command-line-interface-tools)
    - [Generating Html Reports](#generating-html-reports)
- [Limitations of the code coverage tool](#tips-to-run-test-cases-in-both-espresso-and-robolectric)

# Overview
In software engineering, code coverage, also called test coverage, is a percentage measure of the degree to which the source code of a program is executed when a particular test suite is run. A program with high code coverage has more of its source code executed during testing, which suggests it has a lower chance of containing undetected software bugs compared to a program with low code coverage. 

# Understanding code coverage
Code coverage measures the extent to which the code is tested by the automated tests. It indicates whether all parts of the code are examined to ensure they function correctly.

Let's take a look at how code coverage works with a simple Kotlin function.

Consider a Kotlin function designed to determine if a number is positive or negative:

```kotlin
fun checkSign(n: Int): String {
    return if (n >= 0) {
        "Positive" 
    } else { 
        "Negative"
    }
}
```

A test is created to verify that this function works correctly:
Please refer to the [Oppia Android testing documentation](https://github.com/oppia/oppia-android/wiki/Oppia-Android-Testing) to learn more about writing tests.

```
import org.junit.Test
import kotlin.test.assertEquals

class checkSignTest {
    @Test
    fun testCheckSign_withPositiveInteger_returnsPositive() {
        assertEquals("Positive", checkSign(4))
    }
}
```

This test checks whether passing a positive integer '+4' `checkSign(4)` correctly returns "Positive" as output. 
However, it doesn’t test how the function handles negative numbers. This means that only a portion of the function’s behavior is being tested, leaving the handling of negative numbers unverified. 

For thorough testing, the tests should also check how the function responds to negative inputs, this can be done by adding a test case by passing a negative integer to expect a return of "Negative" as output.

```diff
import org.junit.Test
import kotlin.test.assertEquals

class checkSignTest {
    @Test
    fun testCheckSign_withPositiveInteger_returnsPositive() {
        assertEquals("Positive", checkSign(4))
    }

+  @Test
+  fun testCheckSign_withNegativeInteger_returnsNegative() {
+      assertEquals("Negative", checkSign(-7))
+  }
}
```

# Why is code coverage important?
### 1. Minimizes the Risk of Bugs
High code coverage means your code is thoroughly tested. This helps find and fix bugs early.

### 2. Maintains Code Stability
When you make changes to your code, high coverage helps ensure that those changes don’t break existing functionality.

### 3. Facilitates Continuous Integration and Deployment
With high code coverage, you can confidently integrate and deploy code changes more frequently. Automated tests act as a safety check, allowing you to release updates automatically with reduced risk.

### 4. Encourages Comprehensive Testing
Striving for high code coverage encourages to write tests for all parts of the code, including edge cases and less common scenarios, while preparing the application to handle unexpected conditions gracefully.

### 5. Provides Confidence in Code Quality
Achieving a high percentage of code coverage gives confidence in the quality of the code. It also helps in maintaining a high standard of code quality over time.

#
>The ultimate Goal is to reach 100% Code Coverage.
#

# How to use the code coverage tool?

Oppia supports code coverage analysis through two primary methods:
1. Continuous Integration (CI) Checks on Pull Requests (PRs)
2. Local Command-Line Interface (CLI) Tools

## 1. Continuous Integration Checks on Pull Requests

Once a pull request (PR) is created, the Continuous Integration (CI) system automatically triggers a coverage check on all modified files. 

Note: The coverage checks are initiated only after the unit tests have successfully passed.

![image](https://github.com/user-attachments/assets/c8140ec1-0d82-4e31-b5e8-c171551181af)

Following the completion of the coverage analysis, a detailed coverage analysis report will be uploaded as a comment on your PR.

![image](https://github.com/user-attachments/assets/855aadb9-a0bd-401e-8a04-4b6551eb427e)


## 1.1 Understanding the CI Coverage Report


Let's look at a sample coverage report to understand the details it provides.

## Coverage Report

### Results
Number of files assessed: 5 <br>
Overall Coverage: **94.26%** <br>
Coverage Analysis: **FAIL** :x: <br>
##

### Failure Cases

| File | Failure Reason | Status |
|------|----------------|:------:|
| File.kt | No appropriate test file found for File.kt. | :x: |

### Failing coverage

| File | Coverage | Lines Hit | Status | Min Required |
|------|:--------:|----------:|:------:|:------------:|
| <details><summary>RunCoverage.kt</summary>scripts/src/java/org/oppia/android/scripts/coverage/RunCoverage.kt</details> | 51.38% | 148 / 288 | :x: | 70% |
| <details><summary>MathModel.kt</summary>utility/src/main/java/org/oppia/android/util/parser/math/MathModel.kt</details> | 77.78% | 7 / 9 | :x: | 80% _*_ |
| <details><summary>MultipleChoiceInputModule.kt</summary>domain/src/main/java/org/oppia/android/domain/classify/rules/multiplechoiceinput/MultipleChoiceInputModule.kt</details> | 10.00% | 1 / 10 | :x: | 30% _*_ |

>**_*_** represents tests with custom overridden pass/fail coverage thresholds

### Passing coverage

<details>
<summary>Files with passing code coverage</summary><br>

| File | Coverage | Lines Hit | Status | Min Required |
|------|:--------:|----------:|:------:|:------------:|
| <details><summary>MathTokenizer.kt</summary>utility/src/main/java/org/oppia/android/util/math/MathTokenizer.kt</details> | 94.26% | 197 / 209 | :white_check_mark: | 70% |
</details>

### Exempted coverage
<details><summary>Files exempted from coverage</summary> <br>
<details><summary>ActivityComponent.kt</summary>app/src/main/java/org/oppia/android/app/activity/ActivityComponent.kt</details>
<details><summary>TestExemptedFile.kt</summary>app/src/main/java/org/oppia/android/app/activity/TestExemptedFile.kt</details>
<details><summary>SourceIncompatible.kt</summary>app/src/main/java/org/oppia/android/app/activity/SourceIncompatible.kt</details>
</details>

#

The coverage report header provides an overview of the coverage analysis:

### 1. Report Overview Section

#

### Results
Number of files assessed: 5 <br>
Overall Coverage: **94.26%** <br>
Coverage Analysis: **FAIL** :x: <br>

#

- **Number of Files Assessed:** <br>This displays the number of Kotlin files included in the coverage analysis. Files with other extensions, such as .xml, .json, or .md, are excluded from this analysis.

- **Overall Coverage:** <br>This reflects the average code coverage percentage for the files modified in the current pull request. It provides a snapshot of how thoroughly the new code is tested.

- **Coverage Analysis:** <br>This indicates whether the pull request passes the coverage analysis. A check mark denotes a passing result, while an X mark indicates a failure.

### 2. Report Details Section

#

**2.a. Failure Cases**

### Failure Cases

| File | Failure Reason | Status |
|------|----------------|:------:|
| File.kt | No appropriate test file found for File.kt. | :x: |

This section lists files that failed to acquire coverage data. Failures may occur due to various reasons, including:

- The absence of an appropriate test file for the respective source file, preventing coverage analysis.
- Bazel failing to collect coverage data for the source file.
- Bazel lacking a reference to the required source file in the collected data.
- Other potential reasons are still under exploration.
The table has two columns:

1. **File:** Displays the file for which the error occurred.
2. **Failure Reason:** Describes the reason for the failure.

Note: If this table or section is not present in the coverage report, it indicates that no changes exhibited failure

#

**2.b. Failing coverages**

#

**2.c. Passing coverages**

#

**2.d. Exempted coverages**










<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### Dump resources


![image](https://github.com/user-attachments/assets/d6ff03cf-4d85-4a8b-87c7-f2c654646777)

![image](https://github.com/user-attachments/assets/5539e45b-3552-4b68-ad8a-bf4f98321090)

![image](https://github.com/user-attachments/assets/c8140ec1-0d82-4e31-b5e8-c171551181af)

![image](https://github.com/user-attachments/assets/728071ae-992b-4847-aa8c-d179bbc922df)

![image](https://github.com/user-attachments/assets/9505377b-d858-4a27-816d-61e1f3805f98)

![image](https://github.com/user-attachments/assets/6abc24c1-5bd7-4ffa-aaaa-703caf0595d2)