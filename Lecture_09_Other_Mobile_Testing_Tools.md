# 📱 CSE379: Mobile Automated Testing
## Lecture 9 — Other Mobile Testing Tools
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 25, 26, 27, 28** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–25 min | 🟦 Basics of Katalon Studio |
| 25–50 min | 🟩 Basics of Espresso |
| 50–70 min | 🟨 Basics of Robotium |
| 70–90 min | 🟧 Basics of Selendroid |
| 90–100 min | ✅ Checkpoint, Tool Comparison & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO6)
By the end of this lecture, students will be able to:
- Explain what Katalon Studio, Espresso, Robotium, and Selendroid are
- Compare each tool against Appium and identify when to choose it instead
- Write a minimal example test in each framework

```mermaid
mindmap
  root((Mobile Testing<br/>Tool Landscape))
    Appium
      Cross-platform
      Black-box
      Our main course tool
    Katalon Studio
      Low-code
      Built on Appium+Selenium
    Espresso
      Google native
      In-process, fast
    Robotium
      Legacy Android
      Instrumentation-based
    Selendroid
      Legacy Selenium-based
      Older Android versions
```

---
---

## 1️⃣ Basics of Katalon Studio 🟦 *(25 min)*

> **Katalon Studio** is a **low-code** test automation platform built *on top of* Appium and Selenium — designed to make automation accessible to testers with limited coding experience.

```mermaid
graph TD
    A[Katalon Studio] --> B[Built on Appium + Selenium]
    A --> C[Record & Playback]
    A --> D[Keyword-driven Testing]
    A --> E[Built-in Reporting Dashboard]
```

| Feature | Description |
|---|---|
| **Record & Playback** | Perform actions on the app; Katalon auto-generates test steps |
| **Keyword-driven** | Drag-and-drop test steps like "Click," "Verify Text," "Set Text" |
| **Object Repository** | Centralized storage of element locators, reusable across tests |
| **Reporting** | Built-in HTML/PDF test execution reports out of the box |

**How it relates to Appium:**
```mermaid
graph LR
    A[Katalon Studio UI] --> B[Generates Groovy Code]
    B --> C[Executes via Appium/Selenium underneath]
    C --> D[Real Device / Emulator]
```

**Illustrative minimal example — the Groovy code Katalon generates behind a "Click" step:**
```groovy
WebUI.callTestObject('Object Repository/Page_Calculator/button_7', [:])
WebUI.callTestObject('Object Repository/Page_Calculator/button_plus', [:])
WebUI.callTestObject('Object Repository/Page_Calculator/button_8', [:])
WebUI.callTestObject('Object Repository/Page_Calculator/button_equals', [:])
```

| When to Choose Katalon over Raw Appium |
|---|
| Team has manual testers with limited coding skills |
| Need fast test creation via record & playback |
| Want built-in reporting without extra setup |

> 📌 **Reference**: `katalon.com` (see OR-3 in course reading list)

---

## 2️⃣ Basics of Espresso 🟩 *(25 min)*

> **Espresso** is Google's official native testing framework for Android — built to test an app **from the inside**, using the app's own source code.

```mermaid
graph TD
    A[Espresso] --> B[Runs in-process with the app]
    A --> C[Auto-synchronizes with UI thread]
    A --> D[Requires app source code access]
    A --> E[Can be wrapped by Appium's Espresso Driver]
```

| Feature | Espresso | Appium (UiAutomator2) |
|---|---|---|
| Runs | In-process (inside the app) | Out-of-process (via HTTP server) |
| Speed | ⚡ Very fast | Slower |
| Source access | ✅ Required | ❌ Not required |
| Cross-app testing | ❌ Only tests your own app | ✅ Can test any installed app |
| Sync waits | Automatic | Manual (`WebDriverWait`) |

**Illustrative minimal example — Espresso native test (Java/Kotlin, run inside Android Studio):**
```java
@Test
public void testAdditionSevenPlusEight() {
    onView(withId(R.id.digit_7)).perform(click());
    onView(withId(R.id.op_add)).perform(click());
    onView(withId(R.id.digit_8)).perform(click());
    onView(withId(R.id.eq)).perform(click());

    onView(withId(R.id.result_final)).check(matches(withText("15")));
}
```

> 💡 **Compare to Appium**: notice how Espresso's `onView(...).perform(click())` reads similarly to Appium's `driver.findElement(...).click()` — same idea, different execution layer (in-process vs HTTP server).

| When to Choose Espresso over Appium |
|---|
| You own the app's source code |
| You want the fastest possible test execution |
| Tests run as part of the Android CI build itself |

> 📌 **Reference**: `developer.android.com/training/testing/espresso` (see OR-4)

---

## 3️⃣ Basics of Robotium 🟨 *(20 min)*

> **Robotium** is one of the earliest Android UI test automation frameworks, built on top of Android's **Instrumentation** framework — largely a legacy tool today, but historically important.

```mermaid
graph TD
    A[Robotium] --> B[Built on Android Instrumentation]
    A --> C[Combines Unit + UI testing]
    A --> D[Requires app + test APK to be signed with same key]
    A --> E[No longer actively maintained]
```

| Feature | Description |
|---|---|
| **Instrumentation-based** | Runs as part of the same process as the app under test |
| **Combined testing** | Could mix unit-test assertions with UI interactions |
| **Signing requirement** | Test APK and app APK must share the same signing key |
| **Status today** | Largely superseded by Espresso and Appium |

**Illustrative minimal example (historical reference):**
```java
public class RobotiumCalculatorTest extends ActivityInstrumentationTestCase2<Calculator> {
    private Solo solo;

    public void setUp() throws Exception {
        solo = new Solo(getInstrumentation(), getActivity());
    }

    public void testAddition() {
        solo.clickOnView(solo.getView(R.id.digit_7));
        solo.clickOnView(solo.getView(R.id.op_add));
        solo.clickOnView(solo.getView(R.id.digit_8));
        solo.clickOnView(solo.getView(R.id.eq));
        solo.assertCurrentActivity("Result should show 15", Calculator.class);
    }
}
```

> ⚠️ **Why we cover it briefly**: Robotium is rarely used in new projects, but understanding it helps you read legacy test suites in older Android codebases you may inherit on the job.

> 📌 **Reference**: `methodsandtools.com/tools/robotium.php` (see RW-1)

---

## 4️⃣ Basics of Selendroid 🟧 *(20 min)*

> **Selendroid** is a Selenium-based test automation framework for Android, one of the tools that **inspired Appium's design** — it exposes the WebDriver API for native, hybrid, and mobile web apps.

```mermaid
graph TD
    A[Selendroid] --> B[Implements Selenium WebDriver API]
    A --> C[Supports Native + Hybrid + Web apps]
    A --> D[Predecessor influence on Appium design]
    A --> E[Best for older Android versions]
```

| Feature | Description |
|---|---|
| **WebDriver-based** | Same API style Selenium users already know |
| **Hot plug-in** | Can inspect running apps without restarting |
| **Selendroid Inspector** | Similar concept to Appium Inspector, for element discovery |
| **Best suited for** | Legacy/older Android OS versions (API 10–19) |

**Illustrative minimal example:**
```java
SelendroidCapabilities capabilities = new SelendroidCapabilities("com.example.shopping:1.0");
SelendroidDriver driver = new SelendroidDriver(capabilities);

driver.findElement(By.id("username_field")).sendKeys("professor123");
driver.findElement(By.id("login_btn")).click();
```

> 💡 **Historical Note**: Many of Appium's design choices (using the WebDriver protocol for mobile) were directly influenced by Selendroid's approach — Appium then extended this to also support iOS.

> 📌 **Reference**: `selendroid.io` (see OR-5)

---
---

## 🧭 Tool Comparison Summary

| Tool | Type | Source Access Needed? | Best For |
|---|---|---|---|
| **Appium** | Cross-platform, black-box | ❌ No | Our course's primary tool — any app, any platform |
| **Katalon Studio** | Low-code, built on Appium/Selenium | ❌ No | Teams with limited coding experience |
| **Espresso** | Native Android, in-process | ✅ Yes | Fast tests when you own the app source |
| **Robotium** | Legacy Instrumentation-based | ✅ Yes | Reading/maintaining old legacy test suites |
| **Selendroid** | WebDriver-based, legacy Android | ❌ No | Older Android OS versions |

```mermaid
graph LR
    A{Choosing a Tool} --> B{Own the source code?}
    B -->|No| C[Appium or Katalon]
    B -->|Yes| D{Need max speed?}
    D -->|Yes| E[Espresso]
    D -->|Legacy project| F[Robotium]
    A --> G{Very old Android version?}
    G -->|Yes| H[Selendroid]
```

---
---

## ✅ Checkpoint — Lecture 9

**Quick Recall Quiz:**
1. What makes Katalon Studio "low-code" compared to raw Appium scripting?
2. Why is Espresso faster than Appium's UiAutomator2 driver?
3. What historical limitation does Robotium have regarding APK signing?
4. Which tool directly influenced Appium's WebDriver-based design?
5. Fill in the comparison table from memory: which tools need app source access?

**Practical Checklist:**
- [ ] Identified which of the 4 tools would best suit a given scenario (discussed in class)
- [ ] Read and understood one code sample from each tool
- [ ] Compared all 4 tools + Appium in a single summary table

---

## 🎓 Course Wrap-up: What's Left in the Instruction Plan

| Practical | Content |
|---|---|
| **Practical 29** | Spill Over — buffer session for any incomplete practicals from Lectures 1–9 |

This completes all **unique lecture content** across the Instruction Plan (Practicals 1–28). Practical 29 is reserved for revisiting any topic the class needs more time on, per the instructor's discretion.

*End of Lecture 9 — End of Core Course Content.*
