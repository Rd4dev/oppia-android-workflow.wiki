## Table of Contents

- [What is Behavioral Coverage?](#what-is-behavioral-coverage)
- [Understanding Behavioral Coverage and its Importance](#understanding-behavioral-coverage-and-its-importance)
- [Writing Effective Tests](#writing-effective-tests)
  - [Understand the Requirements](#1-understanding-the-requirements)
  - [Writing Clear and Descriptive Test Cases](#2-writing-clear-and-descriptive-test-cases)
  - [Focusing on Specific Test Cases](#3-focusing-on-specific-test-cases)
  - [Covering Different Scenarios](#4-covering-different-scenarios)
  - [Exception Handling](#4-exception-handling)
  - [Checking all Conditions](#5-checking-all-conditions)


# What is Behavioral Coverage?

Behavioral coverage refers to the practice of testing various behaviors or functional aspects of your code to ensure it operates correctly under different scenarios. Instead of merely executing lines of code, it focuses on validating that all specified behaviors, edge cases, and conditions are correctly handled by the code.

## Understanding Behavioral Coverage and its Importance

Focusing on behavioral coverage is essential because:

- Multiple Behaviors per Line: A single line of code can produce multiple behaviors depending on input values and conditions.
- Comprehensive Testing: High line coverage doesn’t guarantee all behaviors are tested. Behavioral coverage ensures every scenario, including edge cases and exceptions, is validated.
- Quality Over Quantity: Achieving high line coverage might give a false sense of security. Testing all possible behaviors ensures higher quality and robustness.

Let's understand it better with a sample function. Consider this function that validates a name:

```
fun getName(name: String? = " ") =
    name?.takeIf { it.all { char -> char.isLetterOrWhitespace() } }
        ?: throw IllegalArgumentException("Invalid name")
```

### Line Coverage Testing

A basic test case for line coverage might look like this:

```
@Test fun testValidName() {
    // Tests line coverage by hitting the line where name is accessed
    assertThat(getName("Alice"), equalTo("Alice")) 
}
```

**Line Coverage Result:** This test covers the line of code but doesn’t test all scenarios.

### Behavioural Coverage Testing

To ensure behavioral coverage, the test needs to verify various conditions:

```
@Test fun testGetName_withDefaultValue_result(getName()) {
    // Default value when no name is provided
    assertThat(getName(), equalTo(" ")) 
}

@Test fun testGetName_withNullName_throwsException() {
    // Exception for null value
    assertThrows<IllegalArgumentException> { getName(null) } 
}

@Test fun testGetName_withSpecialCharacters_throwsException() {
    // Exception for special characters
    assertThrows<IllegalArgumentException> { getName("!@#$%^&*()") } 
}

@Test fun testGetName_withEmptyName_result(getName("")) {
    // Empty string should use default value
    assertThat(getName(""), equalTo(" ")) 
}

@Test fun testGetName_withWhitespaceName_result(getName("   ")) {
    // Whitespace name
    assertThat(getName("   "), equalTo("   ")) 
}
```

**Behavioural Coverage Result:** These tests ensure that all potential behaviors, including edge cases and exceptions, are covered, providing a more thorough validation.

### Quality > Percentage

While line coverage might reach 100% with a single test, it doesn’t ensure that all scenarios are tested. Behavioral coverage ensures quality by validating all possible scenarios and edge cases, which is more important for reliable software.

For more details on testing methodologies specific to Oppia Android, please refer to the [Oppia Android Testing](https://github.com/oppia/oppia-android/wiki/Oppia-Android-Testing).

# Writing Effective Tests

Writing effective tests is crucial for ensuring that your code behaves correctly under various conditions. Good testing practices help you identify issues early, maintain high code quality, and ensure that changes or new features do not break existing functionality. This guide focuses on how to write tests that not only check if your code runs but also verify that it performs as expected in different scenarios.

## 1. Understanding the Requirements

Before you start writing tests, it's essential to thoroughly understand the requirements or specifications for the functionality you are testing. This ensures that your tests accurately reflect what the code is supposed to do.

#

**Example User Story and Specification:**

| **Aspect**               | **Details**                                   |
|--------------------------|-----------------------------------------------|
| **User Story**           | As a shopper, I want to check if an item’s price is within my budget. If the price is above my budget, I shouldn’t buy it. If it’s within my budget, I should buy it. |
| **Function Name**        | `shouldBuyItem`                               |
| **Inputs**               | - `price`: A double representing the item's price.<br>- `budget`: A double representing the maximum amount you’re willing to spend. |
| **Output**              | A boolean indicating whether the item should be bought. |
| **Behavior**            | - Return `true` if the price is less than or equal to the budget.<br>- Return `false` if the price is greater than the budget. |

**Requested Feature Code:**

The function to determine if an item should be bought based on the price and budget is,

```
fun shouldBuyItem(price: Double, budget: Double): Boolean {
    return price <= budget
}
```

**Respective Test Case:**

To ensure that the shouldBuyItem function works correctly, we can add the following test cases,

```
@Test
fun testShouldBuyItem_withPriceWithinBudget_returnsTrue() {
    assertTrue(shouldBuyItem(50.0, 100.0))
}

@Test
fun testShouldBuyItem_withPriceAboveBudget_returnsFalse() {
    assertFalse(shouldBuyItem(150.0, 100.0))
}
```

## 2. Writing Clear and Descriptive Test Cases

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

## 3. Focusing on Specific Test Cases

When testing a function that performs multiple actions, it's crucial to write test cases that focus on individual aspects of the function. This approach allows you to isolate and identify issues more effectively if a test fails, rather than dealing with a more complex failure analysis.

### Why Focus on Specific Test Cases?
Testing one thing at a time helps:

- Identify Issues More Easily: If a test fails, you know precisely which aspect of the function is problematic.
- Improve Test Clarity: Each test case has a clear purpose, making tests easier to read and maintain.
- Isolate Failures: Helps in pinpointing issues related to a specific behavior or output.

Consider a function that manages a food order process. This function does the following:

1. Lists the food items.
2. Calculates the total price.
3. Display the order.
4. Checks if the payment has been made and provides the corresponding message.

```
fun processOrder(order: List<String>, paymentMade: Boolean): String {
    // List the food items
    val itemList = order.joinToString(", ")
    
    // Calculate total price (mocked here for simplicity)
    val totalPrice = order.size * 10.0
    
    // Display order
    println("Order: $itemList")
    println("Total: $totalPrice")
    
    // Payment status
    return if (paymentMade) "Payment successful" else "Payment pending"
}
```

**Potential output with payment made:**

```
Order: Pizza, Burger
Total: 20.0
Result: Payment successful
```

### Testing the Entire Functionality

**Single Test Case:**

```
@Test
fun testProcessOrder_allSteps_returnsCorrectMessage() {
    val result = processOrder(listOf("Pizza", "Burger"), paymentMade = true)
    assertThat(result).isEqualTo("Payment successful")
}
```

**Difficulties in Testing All Aspects Together:**

- Complex Failure Diagnosis: If this test fails, you need to diagnose whether the issue lies in listing items, calculating the total, displaying the order, or payment status.
- Less Focused: It does not target individual aspects of the function, making it harder to identify which specific action failed.

### Testing Specific Aspects

**Test Case 1: Testing Listing items**

```
@Test
fun testProcessOrder_listsItems_correctly() {
    processOrder(listOf("Pizza", "Burger"), paymentMade = true)
    val output = outContent.toString().trim()
    assertThat(output, containsString("Order: Pizza, Burger"))
}
```

**Test Case 2: Calculates Total**

```
@Test
fun testProcessOrder_calculatesTotal_correctly() {
    processOrder(listOf("Pizza", "Burger"), paymentMade = true)
    val output = outContent.toString().trim()
    assertThat(output, containsString("Total: 20.0"))
}
```

**Test Case 3: Payment Success**

```
@Test
fun testProcessOrder_paymentSuccessful() {
    processOrder(listOf("Pizza", "Burger"), paymentMade = true)
    val output = outContent.toString().trim()
    assertThat(output, containsString("Payment successful"))
}
```

**Test Case 4: Payment Pending**

```
@Test
fun testProcessOrder_paymentPending() {
    processOrder(listOf("Pizza", "Burger"), paymentMade = false)
    val output = outContent.toString().trim()
    assertThat(output, containsString("Payment pending"))
}
```

**Benefits of specific test cases:**

- Clear Purpose: Each test case has a single, well-defined objective, making the tests more readable and maintainable.
- Easier Debugging: Focusing on one aspect makes it easier to pinpoint and fix issues.
- Improved Coverage: Ensures that each individual functionality of the method is tested thoroughly.

## 4. Covering Different Scenarios

To ensure robust testing, it's crucial to cover various scenarios your function might encounter. This involves testing the function with a range of inputs, including positive numbers, negative numbers, zero, and edge cases. Each scenario should be tested to verify that your function behaves correctly across different conditions.

Consider a function `checkSign` that takes an integer and returns a string indicating whether the number is positive, negative, or zero.

```
fun checkSign(number: Int): String {
    return when {
        number > 0 -> "Positive"
        number < 0 -> "Negative"
        else -> "Zero"
    }
}
```

### Testing different scenerios

Positive Number: Verifies that the function correctly identifies positive numbers.

```
@Test
fun testCheckNumber_forPositiveInput_returnsPositive() {
    assertThat(checkNumber(5), equalTo("Positive"))
}
```

Negative Number: Ensures that negative numbers are correctly classified.

```
@Test
fun testCheckNumber_forNegativeInput_returnsNegative() {
    assertThat(checkNumber(-3), equalTo("Negative"))
}
```

Zero: Checks that zero is handled correctly.

```
@Test
fun testCheckNumber_forZeroInput_returnsZero() {
    assertThat(checkNumber(0), equalTo("Zero"))
}
```

Maximum Value: Tests the function with Int.MAX_VALUE to ensure it handles the upper boundary.

```
@Test
fun testCheckNumber_forMaxValue_returnsPositive() {
    assertThat(checkNumber(Int.MAX_VALUE), equalTo("Positive"))
}
```

Minimum Value: Tests the function with Int.MIN_VALUE to ensure it handles the lower boundary.

```
@Test
fun testCheckNumber_forMinValue_returnsNegative() {
    assertThat(checkNumber(Int.MIN_VALUE), equalTo("Negative"))
}
```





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

## 4. Exception Handling

Exception Handling is a critical aspect of testing that ensures your code can handle and recover from error conditions gracefully.

- Ensure Error Conditions Are Managed Gracefully:
  - You need to verify that your application responds correctly when invalid or unexpected inputs are provided. For instance, if your function is designed to throw an exception when it receives null, you should test that it does so correctly.

- Verify Correct Exception Types:
  - Testing should confirm that the correct type of exception is thrown. This ensures that your error handling logic is specific and accurate.

```
@Test
fun testCheckSign_forNullInput_throwsIllegalArgumentException() {
    assertThrows<IllegalArgumentException> {
        checkSign(null)
    }
}
```

- Check for Proper Exception Messages:
  - It's important to ensure that exceptions include meaningful and informative messages that help diagnose issues. This can be tested by verifying the content of the exception message.

```
@Test
fun testCheckSign_forNullInput_throwsIllegalArgumentException() {
    val exception = assertThrows<IllegalArgumentException> {
        checkNumber(null)
    }
    assertThat(exception).contains("Value cannot be null")
}
```

- Ensure Exceptions Are Thrown at Correct Times:
  - Ensure that exceptions are thrown only under the right conditions and not during normal operations.

```
@Test
fun testCheckSign_forNullInput_throwsIllegalArgumentException() {
    // Normal case exception should not be thrown
    assertThrows<IllegalArgumentException> {
        checkSign(null)
    }
}

@Test
fun testCheckSign_forNullInput_throwsIllegalArgumentException() {
    // Null case exception should be thrown
    val exception = assertThrows<IllegalArgumentException> {
        checkNumber(null)
    }
    assertThat(exception).contains("Value cannot be null")
}
```

- Include Edge Cases:
  - Consider edge cases where exceptions might be thrown, such as boundary values or extreme input scenarios.

## 5. Checking all Conditions

To ensure your code is thoroughly tested, you need to check all relevant conditions and paths through your code. This means evaluating every possible scenario that your code might encounter.

Consider this example function:
```
fun calculateFee(age: Int, isMember: Boolean): Double {
    return if (isMember) {
        if (age < 18) {
            5.0
        } else {
            10.0
        }
    } else {
        if (age < 18) {
            10.0
        } else {
            20.0
        }
    }
}
```

The test should verify all possible conditions:
- Test if isMember is true and age < 18.
- Test if isMember is true and age >= 18.
- Test if isMember is false and age < 18.
- Test if isMember is false and age >= 18.

### WIP
