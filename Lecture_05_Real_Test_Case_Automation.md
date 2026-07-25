# 📱 CSE379: Mobile Automated Testing
## Lecture 5 — Real Test Case Automation (Shopping App)
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 13, 14** (Instruction Plan — same topic set, repeated across batches)
> 🛒 Sample App under Test (AUT): **Shopping App**

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–15 min | 📝 TC1: Filling the Form Details for Shopping |
| 15–30 min | 🔔 TC2: Verifying Toast Messages for Error Validations |
| 30–50 min | 📜 TC3: Scrolling in Product List (Appium Android Scroll) |
| 50–70 min | 🔍 TC4: Dynamically Selecting Product by Scanning List Text |
| 70–85 min | 💰 TC5: Validating Total Amount Generated Functionality |
| 85–95 min | ♻️ TC6: Code Optimization with User-Defined Functions |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO1, CO3)
By the end of this lecture, students will be able to:
- Automate a real shopping-app form submission end-to-end
- Validate toast/error messages programmatically
- Perform Android scroll gestures via Appium
- Dynamically locate an element by scanning visible text
- Validate computed business values (like cart totals)
- Refactor repetitive automation code into reusable functions

```mermaid
graph TD
    A[Shopping App Test Suite] --> B[TC1: Fill Form]
    A --> C[TC2: Toast Validation]
    A --> D[TC3: Scroll List]
    A --> E[TC4: Dynamic Selection]
    A --> F[TC5: Total Amount]
    A --> G[TC6: Code Optimization]
    B --> C --> D --> E --> F --> G
```

---
---

## 1️⃣ TC1: Filling the Form Details for Shopping 📝 *(15 min)*

**Goal**: Automate entering customer details (name, address, phone) into a shopping checkout form.

```java
public void fillShippingForm(AndroidDriver driver) {
    driver.findElement(By.id("com.example.shopping:id/name_field"))
          .sendKeys("Prof. Sharma");

    driver.findElement(By.id("com.example.shopping:id/address_field"))
          .sendKeys("123 LPU Campus Road");

    driver.findElement(By.id("com.example.shopping:id/phone_field"))
          .sendKeys("9876543210");

    driver.findElement(By.id("com.example.shopping:id/submit_btn"))
          .click();

    System.out.println("✅ Shipping form submitted");
}
```

> 💡 **Best Practice**: Always `.clear()` before `.sendKeys()` if the field might have placeholder/leftover text from a previous run.

---

## 2️⃣ TC2: Verifying Toast Messages for Error Validations 🔔 *(15 min)*

**Goal**: Submit an invalid/incomplete form and confirm the app shows the correct error toast.

```mermaid
sequenceDiagram
    participant Test as Test Script
    participant App as Shopping App
    Test->>App: Submit form with empty "Phone" field
    App-->>Test: Toast: "Phone number is required"
    Test->>Test: Assert toast text matches expected
```

```java
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.time.Duration;
import org.testng.Assert;

@Test
public void testEmptyPhoneShowsError() {
    driver.findElement(By.id("com.example.shopping:id/name_field")).sendKeys("Prof. Sharma");
    driver.findElement(By.id("com.example.shopping:id/submit_btn")).click();

    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
    WebElement toast = wait.until(
        ExpectedConditions.presenceOfElementLocated(By.xpath("//android.widget.Toast"))
    );

    Assert.assertEquals(toast.getText(), "Phone number is required");
    System.out.println("✅ Correct error toast shown");
}
```

> ⚠️ **Note**: Toasts disappear after a few seconds — always wrap detection in a `WebDriverWait`, never a fixed `Thread.sleep()` guess.

---

## 3️⃣ TC3: Scrolling in Product List (Appium Android Scroll) 📜 *(20 min)*

**Goal**: Scroll down a long product list to reveal items not visible on screen.

```mermaid
flowchart LR
    A[Product List On Screen] -->|UiScrollable scroll gesture| B[More Products Revealed]
    B --> C[Target Product Now Visible]
```

**Method 1 — UiAutomator's built-in `UiScrollable` (via `-android uiautomator`):**
```java
driver.findElement(AppiumBy.androidUIAutomator(
    "new UiScrollable(new UiSelector().scrollable(true))"
    + ".scrollIntoView(new UiSelector().textContains(\"Wireless Mouse\"))"
));
```

**Method 2 — W3C Actions-based swipe (works cross-platform-style):**
```java
import org.openqa.selenium.interactions.PointerInput;
import org.openqa.selenium.interactions.Sequence;
import java.util.Collections;

PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
Sequence swipe = new Sequence(finger, 0);
swipe.addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), 500, 1500));
swipe.addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()));
swipe.addAction(finger.createPointerMove(Duration.ofMillis(600), PointerInput.Origin.viewport(), 500, 400));
swipe.addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));
driver.perform(Collections.singletonList(swipe));
```

| Method | Best For |
|---|---|
| `UiScrollable` | Scrolling to a specific known element (by text) |
| W3C Actions swipe | General swipe gestures, precise pixel control |

### ✅ Mini-Activity (5 min)
Discuss: *why might `UiScrollable` fail on a Hybrid app with a WebView product list?* (Answer: it only understands native Android views, not web DOM elements.)

---

## 4️⃣ TC4: Dynamically Selecting Product by Scanning List Text 🔍 *(20 min)*

**Goal**: Instead of hardcoding a product's position, find it by scanning visible text — robust against list-order changes.

```java
import java.util.List;

public WebElement findProductByName(AndroidDriver driver, String productName) {
    List<WebElement> allProducts = driver.findElements(
        By.xpath("//android.widget.TextView[@resource-id='com.example.shopping:id/product_name']")
    );

    for (WebElement product : allProducts) {
        if (product.getText().trim().equalsIgnoreCase(productName)) {
            return product;
        }
    }
    throw new RuntimeException("Product not found: " + productName);
}

// Usage
WebElement mouse = findProductByName(driver, "Wireless Mouse");
mouse.click();
```

**Alternative — pure XPath with `contains()`:**
```java
WebElement product = driver.findElement(
    By.xpath("//android.widget.TextView[contains(@text,'Wireless Mouse')]")
);
product.click();
```

```mermaid
flowchart TD
    A[Get all product name elements] --> B[Loop through list]
    B --> C{Text matches target?}
    C -->|Yes| D[Return this element]
    C -->|No| B
    D --> E[Click / interact]
```

---

## 5️⃣ TC5: Validating Total Amount Generated Functionality 💰 *(15 min)*

**Goal**: Add items to cart and verify the displayed total matches the expected sum — a **business logic** validation, not just a UI check.

```java
public double getTotalAmount(AndroidDriver driver) {
    String raw = driver.findElement(
        By.id("com.example.shopping:id/total_amount")
    ).getText();
    return Double.parseDouble(raw.replace("$", "").trim());
}

@Test
public void testTotalAmountAfterAddingTwoItems() {
    addToCart("Wireless Mouse", 25.00);
    addToCart("USB Cable", 5.00);

    double actualTotal = getTotalAmount(driver);
    double expectedTotal = 30.00;

    Assert.assertEquals(actualTotal, expectedTotal, 0.01,
        "❌ Total amount mismatch!");
    System.out.println("✅ Total correctly shown as $" + actualTotal);
}
```

> 📌 **Why this matters**: A UI test that only checks "a number appeared" is weak. Checking the *correct* number catches real business-logic bugs (e.g., a broken discount calculation).

---

## 6️⃣ Code Optimization with User-Defined Functions ♻️ *(10 min)*

Raw, repetitive test code is hard to maintain. We wrap common actions into **reusable methods**.

```java
public class ShoppingActions {
    AndroidDriver driver;

    ShoppingActions(AndroidDriver driver) {
        this.driver = driver;
    }

    // Reusable: enter text into any field by resource-id suffix
    public void enterText(String fieldId, String value) {
        WebElement field = driver.findElement(By.id("com.example.shopping:id/" + fieldId));
        field.clear();
        field.sendKeys(value);
    }

    // Reusable: get total as a double for calculations
    public double getTotalAmount() {
        String raw = driver.findElement(By.id("com.example.shopping:id/total_amount")).getText();
        return Double.parseDouble(raw.replace("$", "").trim());
    }

    // Reusable: click any button by resource-id suffix
    public void clickButton(String buttonId) {
        driver.findElement(By.id("com.example.shopping:id/" + buttonId)).click();
    }
}
```

**Before vs After:**

| Without Reusable Functions | With Reusable Functions |
|---|---|
| Same `findElement(By.id(...))` repeated in every test | One-line calls: `actions.enterText("name_field", "Prof. Sharma")` |
| A UI change means editing 10+ places | A UI change means editing 1 method |
| Hard to read test intent | Test reads like plain English |

```mermaid
graph LR
    A[Raw Repetitive Code] -->|Refactor| B[ShoppingActions class]
    B --> C[enterText]
    B --> D[getTotalAmount]
    B --> E[clickButton]
    C & D & E --> F[Clean, Readable Test Methods]
```

---
---

## ✅ Checkpoint — Lecture 5

**Quick Recall Quiz:**
1. Why should toast detection use `WebDriverWait` instead of `Thread.sleep()`?
2. Name 2 ways to perform a scroll gesture in Appium.
3. Why is scanning list text more robust than hardcoding an element's position?
4. What does `getTotalAmount()` validate that a simple "toast appeared" check does not?
5. What's the main benefit of wrapping actions into a reusable class like `ShoppingActions`?

**Practical Checklist:**
- [ ] Automated filling and submitting the shipping form
- [ ] Verified a toast error message using `WebDriverWait`
- [ ] Successfully scrolled to a product using `UiScrollable`
- [ ] Dynamically found and clicked a product by scanning text
- [ ] Validated total amount after adding 2 items to cart
- [ ] Refactored at least one repeated action into a reusable method

---

### 📎 Coming Up in Lecture 6
**Agile Testing Fundamentals** — What is Agile, What is Scrum, What is Sprint, What is User Story, How to Give Story Points. *(Practicals 15, 16, 17, 18)*

*End of Lecture 5.*
