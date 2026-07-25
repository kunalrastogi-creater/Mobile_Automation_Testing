# 📱 CSE379: Mobile Automated Testing
## Lecture 3 — Building the Appium Project
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 8, 9, 10** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–15 min | 🎛️ What are Desired Capabilities? |
| 15–30 min | 🏷️ What is a Vendor Prefix & Why Appium Uses It? |
| 30–50 min | 🛠️ Create a Java Project Using Maven (hands-on) |
| 50–70 min | 👨‍💻 Start Driver Session from the Java Program (hands-on) |
| 70–85 min | ✨ Create Driver Session Using Options Class (hands-on) |
| 85–95 min | 🔍 Android: Get appPackage/appActivity + Auto-Launch Emulator |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO1, CO2)
By the end of this lecture, students will be able to:
- Explain Desired Capabilities and why the vendor prefix exists
- Create a Java + Maven project ready for Appium automation
- Start an Appium driver session two ways: raw capabilities and the modern Options class
- Retrieve an app's `appPackage`/`appActivity` and auto-launch an emulator from code

---
---

## 1️⃣ What are Desired Capabilities? 🎛️ *(15 min)*

**Desired Capabilities** are key-value pairs telling Appium *what* to automate and *how* — like a requirements form handed to the Appium server.

```mermaid
graph LR
    A[Desired Capabilities JSON] --> B[platformName: Android]
    A --> C[appium:deviceName: emulator-5554]
    A --> D[appium:app: /path/app.apk]
    A --> E[appium:automationName: UiAutomator2]
```

| Capability | Purpose |
|---|---|
| `platformName` | Android or iOS |
| `appium:deviceName` | Device/emulator identifier |
| `appium:app` | Path to the `.apk` file |
| `appium:automationName` | UiAutomator2 / Espresso / XCUITest |
| `appium:appPackage` | Java package name of the app |
| `appium:appActivity` | Entry-point activity of the app |

> 💡 **Analogy**: Desired Capabilities are like filling out a hotel booking form — you specify room type, dates, and preferences before the hotel (Appium server) can prepare your room (session).

### 🗣️ Quick Discussion (2 min)
*"What happens if you forget to specify `appium:automationName`? "* → Appium falls back to a platform default, which may not be what you intended.

---

## 2️⃣ What is a Vendor Prefix & Why Does Appium Use It? 🏷️ *(15 min)*

Since Appium 2.0 follows the **W3C WebDriver spec**, any capability that isn't part of the *standard* spec **must** carry a vendor prefix — this avoids naming collisions with other WebDriver-based tools like Selenium.

```mermaid
graph TD
    A[W3C WebDriver Standard Caps] -->|no prefix needed| B[platformName, browserName]
    C[Appium-Specific Caps] -->|MUST use vendor prefix| D["appium:deviceName<br/>appium:app<br/>appium:automationName"]
```

> 💡 Think of `appium:` like a **surname** — it tells the WebDriver protocol "this capability belongs to the Appium vendor," preventing clashes with a Selenium capability sharing the same short name.

**Illustrative minimal example — old vs new style:**
```java
// ❌ Old JSON Wire Protocol style (deprecated)
{
  "deviceName": "emulator-5554",
  "app": "/path/app.apk"
}

// ✅ New W3C style with vendor prefix (Appium 2.0)
{
  "platformName": "Android",
  "appium:deviceName": "emulator-5554",
  "appium:app": "/path/app.apk",
  "appium:automationName": "UiAutomator2"
}
```

### ✅ Mini-Activity (3 min)
Ask students to spot which of these need a prefix: `platformName`, `deviceName`, `browserName`, `app`, `automationName`. *(Answer: all except `platformName` and `browserName`.)*

---

## 3️⃣ Create a Java Project Using Maven 🛠️ *(20 min, hands-on)*

```mermaid
flowchart LR
    A[mvn archetype:generate] --> B[Project Skeleton Created]
    B --> C[Edit pom.xml - add dependencies]
    C --> D[mvn clean install]
    D --> E[Project Ready ✅]
```

**Step 1 — Generate project:**
```bash
mvn archetype:generate -DgroupId=com.cse379.appium \
  -DartifactId=AppiumProject \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

**Step 2 — `pom.xml` dependencies:**
```xml
<dependencies>
    <!-- Appium Java Client -->
    <dependency>
        <groupId>io.appium</groupId>
        <artifactId>java-client</artifactId>
        <version>9.3.0</version>
    </dependency>
    <!-- Selenium (required by Appium client) -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.21.0</version>
    </dependency>
    <!-- TestNG for test structure -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

**Step 3 — Build:**
```bash
mvn clean install
```

### 🧪 Hands-on Task (8 min)
Every student generates their own Maven project, adds the 3 dependencies above, and confirms **BUILD SUCCESS**.

---

## 4️⃣ Start Driver Session from the Java Program 👨‍💻 *(20 min, hands-on)*

```java
import io.appium.java_client.android.AndroidDriver;
import org.openqa.selenium.remote.DesiredCapabilities;
import java.net.URL;

public class BasicSession {
    public static void main(String[] args) throws Exception {
        DesiredCapabilities caps = new DesiredCapabilities();
        caps.setCapability("platformName", "Android");
        caps.setCapability("appium:deviceName", "emulator-5554");
        caps.setCapability("appium:automationName", "UiAutomator2");
        caps.setCapability("appium:app", "/Users/prof/apps/shopping-app.apk");

        AndroidDriver driver = new AndroidDriver(
            new URL("http://127.0.0.1:4723"), caps
        );

        System.out.println("Session started: " + driver.getSessionId());
        driver.quit(); // always close the session
    }
}
```

> ⚠️ **Common Mistake**: Forgetting `driver.quit()` leaves the Appium session/app running and blocks the next test — always close what you open.

### 🧪 Hands-on Task (10 min)
Students run `BasicSession.java` and confirm a Session ID prints in the console while the emulator visibly launches the app.

---

## 5️⃣ Create Driver Session Using Options Class ✨ *(15 min, hands-on)*

The **Options class** approach is type-safe and the current best practice — it replaces raw string-based capabilities.

```mermaid
graph LR
    A[UiAutomator2Options] --> B[.setDeviceName]
    A --> C[.setApp]
    A --> D[.setAppPackage]
    A --> E[.setAppActivity]
    B & C & D & E --> F[new AndroidDriver options]
```

```java
import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import java.net.URL;

public class OptionsSession {
    public static void main(String[] args) throws Exception {
        UiAutomator2Options options = new UiAutomator2Options();
        options.setDeviceName("emulator-5554");
        options.setApp("/Users/prof/apps/shopping-app.apk");
        options.setAppPackage("com.example.shopping");
        options.setAppActivity(".MainActivity");
        options.setAutoGrantPermissions(true); // auto-accept permission popups

        AndroidDriver driver = new AndroidDriver(
            new URL("http://127.0.0.1:4723"), options
        );

        System.out.println("App launched successfully ✅");
        driver.quit();
    }
}
```

| DesiredCapabilities (old) | Options class (new) |
|---|---|
| String-based, typo-prone | Method-based: `.setDeviceName()` — IDE autocomplete! |
| No compile-time checking | Compile-time type safety |
| Manual vendor prefixing | Handled automatically internally |

---

## 6️⃣ appPackage/appActivity & Auto-Launching the Emulator 🔍 *(10 min)*

**Finding appPackage/appActivity (from an app already open):**
```bash
adb shell dumpsys window | grep -E 'mCurrentFocus'
# mCurrentFocus=Window{... com.example.shopping/com.example.shopping.MainActivity}
```

**Auto-launching an emulator from Java before starting a session:**
```java
ProcessBuilder pb = new ProcessBuilder(
    System.getenv("ANDROID_HOME") + "/emulator/emulator",
    "-avd", "Pixel_6_API_34"
);
pb.start();
Thread.sleep(45000); // wait for boot (better: poll `adb devices`)
```

---
---

## ✅ Checkpoint — Lecture 3

**Quick Recall Quiz:**
1. Why does `appium:deviceName` need the `appium:` prefix but `platformName` doesn't?
2. List 4 essential Desired Capabilities for an Android session.
3. What Maven command generates a new project skeleton?
4. Why is the `Options` class preferred over raw `DesiredCapabilities`?
5. Which method call auto-accepts permission popups?
6. What ADB command reveals a running app's package and activity?

**Practical Checklist:**
- [ ] Maven project builds with `BUILD SUCCESS`
- [ ] `BasicSession.java` runs and prints a Session ID
- [ ] `OptionsSession.java` runs using `UiAutomator2Options`
- [ ] Successfully retrieved `appPackage`/`appActivity` of an app using `adb`

---

### 📎 Coming Up in Lecture 4
**Locators & Element Interaction** — Id/XPath/Accessibility ID locators, Handling Mobile Popups & Returning Lists of Elements, Extracting Text & Entering Info, Intro to App Features & Test Cases. *(Practical 11)*

*End of Lecture 3.*
