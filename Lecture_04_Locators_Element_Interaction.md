# 📱 CSE379: Mobile Automated Testing
## Lecture 4 — Locators & Element Interaction
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 11** (Android native apps automation with Appium)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–30 min | 🎯 Id, XPath & Accessibility ID Locators (with example) |
| 30–55 min | 🔔 Handling Mobile Popups & Returning Lists of Matching Elements |
| 55–80 min | ⌨️ Extracting Text & Entering Info on Mobile Apps |
| 80–95 min | 📝 Intro to App Features & Test Cases to Automate |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO3)
By the end of this lecture, students will be able to:
- Locate elements using Id, XPath, and Accessibility ID strategies
- Handle mobile popups gracefully and return lists of matching elements
- Extract text from and enter data into UI elements
- Map out the shopping-app test cases coming in future practicals

---
---

## 1️⃣ Locators — Id, XPath & Accessibility ID 🎯 *(30 min)*

Before writing any interaction code, we must first **find** the element. Appium supports several locator strategies, each reading a different attribute of the UI element.

```mermaid
graph TD
    A[Element Locators in Appium] --> B[By.id - resource-id]
    A --> C[By.xpath - full path expression]
    A --> D[AppiumBy.accessibilityId - content-desc]
    B --> B1[Fastest ⚡ - use when available]
    D --> D1[Best for accessibility-labeled elements]
    C --> C1[Slowest 🐢 - use as last resort]
```

| Locator | Attribute Used | Speed | Best When |
|---|---|---|---|
| `By.id` | `resource-id` | ⚡⚡⚡ Fast | Dev added unique IDs |
| `AppiumBy.accessibilityId` | `content-desc` | ⚡⚡ Fast | App follows accessibility guidelines |
| `By.xpath` | Full element path | ⚡ Slow | No id/content-desc available |

> 💡 **Tip**: Always use **Appium Inspector** first to visually confirm the resource-id / content-desc before writing code — never guess.

**Illustrative minimal example — Login screen:**
```java
import org.openqa.selenium.By;
import io.appium.java_client.AppiumBy;
import org.openqa.selenium.WebElement;

// 1. By ID (resource-id) — fastest, most reliable
WebElement username = driver.findElement(By.id("com.example.shopping:id/username_field"));
username.sendKeys("professor123");

// 2. By XPath — use only when no id/accessibility-id exists
WebElement loginBtn = driver.findElement(
    By.xpath("//android.widget.Button[@text='Login']")
);
loginBtn.click();

// 3. By Accessibility ID — content-desc based
WebElement cartIcon = driver.findElement(AppiumBy.accessibilityId("cart_icon"));
cartIcon.click();
```

### ✅ Mini-Activity (5 min)
In pairs, open Appium Inspector on any installed app and find one element locatable by each of the 3 strategies. Write down the exact locator string for each.

---

## 2️⃣ Handling Mobile Popups & Returning Lists of Matching Elements 🔔 *(25 min)*

### Handling Popups

Common popups: **permission dialogs** (camera, location), **app update prompts**, **rating prompts**.

```mermaid
flowchart TD
    A[App Launches] --> B{Popup appears?}
    B -->|Permission Dialog| C[Auto-grant via capability<br/>OR click Allow button]
    B -->|Update/Rating Popup| D[Locate 'Not Now'/'Skip' button<br/>and click]
    B -->|No popup| E[Continue test flow]
    C --> E
    D --> E
```

**Approach 1 — Auto-grant permissions (cleanest):**
```java
options.setAutoGrantPermissions(true);
```

**Approach 2 — Handle manually with wait + try-catch (popup may or may not appear):**
```java
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;
import org.openqa.selenium.support.ui.ExpectedConditions;

try {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
    WebElement allowBtn = wait.until(
        ExpectedConditions.presenceOfElementLocated(
            By.id("com.android.permissioncontroller:id/permission_allow_button"))
    );
    allowBtn.click();
    System.out.println("Permission popup handled ✅");
} catch (Exception e) {
    System.out.println("No popup appeared, continuing test ▶️");
}
```

### Returning a List of Matching Elements

```java
import java.util.List;

// Returning ALL matching elements (e.g., all product cards on a screen)
List<WebElement> productCards = driver.findElements(By.className("android.widget.FrameLayout"));
System.out.println("Number of products found: " + productCards.size());

// Looping through the list
for (WebElement product : productCards) {
    System.out.println("Product text: " + product.getText());
}
```

> 📌 **`findElement` vs `findElements`**: `findElement` throws an error if nothing is found and returns only the *first* match. `findElements` never throws — it returns an empty list if nothing matches, making it safe for "does this exist?" checks.

### ✅ Mini-Activity (5 min)
Write a snippet (on paper or IDE) that returns a list of all buttons on the current screen and prints how many were found.

---

## 3️⃣ Extracting Text & Entering Info ⌨️ *(25 min)*

```java
// ENTERING info — sendKeys()
WebElement nameField = driver.findElement(By.id("com.example.shopping:id/name_field"));
nameField.clear();              // clear existing text first
nameField.sendKeys("Prof. Sharma");

WebElement addressField = driver.findElement(By.id("com.example.shopping:id/address_field"));
addressField.sendKeys("123 LPU Campus Road");

// EXTRACTING info — getText()
WebElement totalLabel = driver.findElement(By.id("com.example.shopping:id/total_amount"));
String totalText = totalLabel.getText();
System.out.println("Total amount shown: " + totalText);

// Extracting a Toast message (common validation need)
WebElement toast = driver.findElement(By.xpath("//android.widget.Toast"));
String toastMsg = toast.getText();
System.out.println("Toast message: " + toastMsg);
```

```mermaid
flowchart LR
    A[findElement locates field] --> B{Action needed?}
    B -->|Enter data| C[.clear + .sendKeys]
    B -->|Read data| D[.getText]
    C --> E[Form submitted]
    D --> F[Assert / print value]
```

> ⚠️ **Common Mistake**: Forgetting `.clear()` before `.sendKeys()` — this appends new text to whatever was already in the field instead of replacing it.

### 🧪 Hands-on Task (10 min)
Each student writes and runs code that enters text into 2 fields of a sample app and extracts text from 1 label, printing it to console.

---

## 4️⃣ Intro to App Features & Test Cases to Automate 📝 *(15 min)*

This section previews the **shopping app** test cases coming in the next practicals — the bridge into hands-on test-case building.

```mermaid
graph TD
    A[Shopping App - Sample AUT] --> B[TC1: Fill shopping form details]
    A --> C[TC2: Verify toast error messages]
    A --> D[TC3: Scroll product list<br/>Appium Android scroll]
    A --> E[TC4: Dynamically select product<br/>by scanning list text]
    A --> F[TC5: Validate total amount<br/>generated functionality]
    A --> G[TC6: Code optimization with<br/>user-defined functions]
```

| Test Case | What it Validates | Core API Used |
|---|---|---|
| Fill form details | Data entry accuracy | `sendKeys()` |
| Toast error validation | Error handling UX | `findElement` + `getText()` |
| Scroll product list | Scroll gestures work | `AndroidDriver.scrollTo` / `UiScrollable` |
| Dynamic product selection | Text-based element search | XPath with `contains(@text,...)` |
| Total amount validation | Business logic correctness | Arithmetic check on `getText()` values |
| Code optimization | Maintainable automation | User-defined reusable methods |

---
---

## ✅ Checkpoint — Lecture 4

**Quick Recall Quiz:**
1. Which locator strategy is generally the fastest, and which is the slowest?
2. What's the difference between `findElement` and `findElements`?
3. Name 2 approaches to handle a permission popup in Appium.
4. Why must you call `.clear()` before `.sendKeys()`?
5. Which method extracts visible text from a WebElement?
6. Name the 6 upcoming shopping-app test cases in one line each.

**Practical Checklist:**
- [ ] Located one element each using `By.id`, `By.xpath`, and `AppiumBy.accessibilityId`
- [ ] Wrote code returning a `List<WebElement>` and printed its size
- [ ] Wrote a try-catch block that gracefully handles an optional popup
- [ ] Entered text into 2 fields and extracted text from 1 label successfully

---

### 📎 Coming Up Next
**Practical 12 is a BYOD-Practical (evaluation slot)** — no new lecture content; students apply Lectures 1–4 to a case-based practical exam individually.

**Lecture 5** will then cover **Real Test Case Automation** — Form Filling, Toast Validation, Scrolling, Dynamic Selection, Total Amount Validation & Code Optimization. *(Practicals 13, 14)*

*End of Lecture 4.*
