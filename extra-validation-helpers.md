## Testing Practices for Effective Validation

Following best practices helps maintain a clear, consistent, and reliable test suite. Let's explore how to apply these practices using a Restaurant Ordering system as an example.

In this example, the `Restaurant` class manages orders and calculates bills while the menu list is provided as a parameter.

**Functionality:**

```kotlin
class Restaurant(private val menu: Map<String, Double>) {
  private var items: List<String> = listOf()

  fun placeOrder(orderItems: List<String>) {
    items = orderItems
    println("Order placed: $items")
    val totalBill = calculateBill()  // Calculate bill internally after placing an order
    println("Total bill: $totalBill")
  }

  private fun calculateBill(): Double {
    return items.sumOf { menu[it] ?: 0.0 }
  }
}
```

### 1. Use of Helper Functions

Helper functions help to reduce redundancy and keep the test focused on its core behavior. They should encapsulate setup tasks that are not directly related to the behavior being tested.

In this case we can create a helper function to initialize the `Restaurant` instance with a menu:

```kotlin
// Helper function to initialize a Restaurant with a menu
fun createRestaurantWithMenu(): Restaurant {
  val menu = mapOf(
    "Burger" to 5.0, 
    "Pizza" to 8.0, 
    "Salad" to 4.0
  )
  return Restaurant(menu)
}
```

**Usage in Test:**

```kotlin
@Test
fun testPlaceOrder_withValidItems_displaysCorrectTotalBill() {
  val restaurant = createRestaurantWithMenu()

  val outputStream = ByteArrayOutputStream()
  System.setOut(PrintStream(outputStream))

  restaurant.placeOrder(listOf("Burger", "Pizza"))

  assertThat(outputStream.toString().trim()).contains("Total bill: 13.0")

  System.setOut(System.out)
}
```

**When to use a Helper Function?**

The createRestaurantWithMenu() function sets up the Restaurant instance with a predefined menu. This setup is a common prerequisite for multiple tests which can help with reducing redundancy. Since the menu setup itself does not affect the specific behavior being tested (e.g., placing an order), it is appropriate to use a helper function for this purpose.

**When not to use a Helper Function?**

However, helper functions should not be used for testing actual behaviors. For example, you should not use a helper function to perform calculations or validate business logic directly. If we included a helper function like calculateBill() for our tests, it would incorrectly blur the lines between setup and actual test behavior.

### 2. Setup and Teardown using `@Before` and `@After`

The @Before and @After annotations in testing frameworks handle setup and cleanup tasks automatically, ensuring a consistent environment for each test. This separation helps maintain clarity and focus in your test cases.

In the previous example, tasks such as initializing streams and creating a restaurant with a menu are not directly related to the core behavior being tested but are necessary for test execution. These tasks support the testing process and help maintain consistency across test cases.

Here's how to utilize @Before and @After annotations to handle these tasks:

```kotlin
class RestaurantTests {
  private lateinit var restaurant: Restaurant
  private lateinit var outputStream: ByteArrayOutputStream

  @Before
  fun setUp() {
    // Initialize the ByteArrayOutputStream to capture output
    outputStream = ByteArrayOutputStream()
    System.setOut(PrintStream(outputStream))

    // Initialize Restaurant with a predefined menu
    restaurant = createRestaurantWithMenu()
  }

  @After
  fun tearDown() {
    // Restore the standard output stream
    System.setOut(System.out)
  }

  @Test
  fun testPlaceOrder_withValidItems_displaysCorrectTotalBill() {
    restaurant.placeOrder(listOf("Burger", "Pizza"))
    assertThat(outputStream.toString().trim()).contains("Total bill: 13.0")
  }
```

By moving non-test-specific tasks like menu creation and output stream handling to @Before and @After, you keep your test focused on verifying specific behaviors. This approach reduces redundancy and enhances clarity, ensuring that each test case remains precise and relevant to its intended behavior.

While `@Before` and `@After` handle setup and teardown, they should not be used to perform actual test logic or validations. Instead, these annotations are for managing the test environment. The actual test logic should be contained within the test cases themselves

---