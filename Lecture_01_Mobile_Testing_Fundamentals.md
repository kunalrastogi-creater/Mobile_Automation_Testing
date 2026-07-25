# 📱 CSE379: Mobile Automated Testing
## Lecture 1 — Mobile Testing Fundamentals & What is Appium
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 1, 2, 3, 4** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–15 min | 🧩 Mobile Testing Challenges |
| 15–30 min | 🎯 Mobile Testing Strategy |
| 30–45 min | 📲 Real Devices, Simulators & Emulators |
| 45–55 min | 🤖 What is Appium? |
| 55–75 min | 🏗️ How Appium Works — Architecture Overview |
| 75–85 min | 📥 Mobile App Installation |
| 85–95 min | 📦 Types of Mobile Apps |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO1)
By the end of this lecture, students will be able to:
- Explain why mobile apps are hard to test
- Describe a layered mobile testing strategy
- Differentiate Real Devices, Emulators, and Simulators
- Define Appium and explain its architecture end-to-end
- Explain how apps are installed and classify app types

---
---

## 1️⃣ Mobile Testing Challenges 🧩 *(15 min)*

Testing a mobile app is fundamentally harder than testing a website because the **environment is not fully in your control**.

```mermaid
mindmap
  root((Mobile Testing<br/>Challenges))
    Device Fragmentation
      Screen Sizes
      OS Versions
      Manufacturers
    Network Conditions
      2G/3G/4G/5G
      Offline mode
      Flaky Wi-Fi
    Interruptions
      Incoming Calls
      SMS / Notifications
      Low Battery Warnings
    Gestures
      Swipe
      Pinch-zoom
      Long-press
    Permissions
      Camera
      Location
      Storage
    Orientation
      Portrait
      Landscape
```

| Challenge | Real-World Example |
|---|---|
| 📱 **Device Fragmentation** | Your app must work on a 5-year-old budget phone *and* the latest flagship |
| 🔋 **Battery/Network** | A shopping app must not crash when the network drops mid-checkout |
| ✋ **Gestures** | A maps app relies on pinch-to-zoom, not just taps |
| 🔔 **Interruptions** | A video call popping up mid-form-fill shouldn't wipe entered data |
| 🔐 **Permissions** | First-launch camera/location permission dialogs vary by OS version |

> 💡 **Instructor Tip**: Ask students to list every phone brand/model in the room — that instant diversity *is* the fragmentation problem.

### 🗣️ Quick Discussion (2 min)
*"Have you ever had an app crash only on your specific phone, but work fine on your friend's?"* — this is device fragmentation in action.

---

## 2️⃣ Mobile Testing Strategy 🎯 *(15 min)*

A mature QA team never tests everything the same way — they **layer** their approach.

```mermaid
graph TD
    A[🧑‍💻 Manual Exploratory Testing] --> B[🤖 UI / E2E Automation - Appium]
    B --> C[🔗 Integration Testing]
    C --> D[⚙️ Unit Testing]
    style D fill:#4CAF50,color:#fff
    style C fill:#8BC34A,color:#fff
    style B fill:#FFC107,color:#000
    style A fill:#F44336,color:#fff
```

| Layer | Who Writes It | Speed | Count |
|---|---|---|---|
| Unit Tests | Developers | ⚡⚡⚡ Fastest | 🔼 Most |
| Integration Tests | Developers/QA | ⚡⚡ Fast | Medium |
| UI/E2E Automation (Appium) | QA/SDET | ⚡ Slower | Few, high-value |
| Manual Exploratory | QA | 🐢 Slowest | 🔽 Fewest |

**A good strategy answers 3 questions:**
1. ✅ *What must never break?* → Automate it (login, checkout, payment)
2. 🔍 *What needs a human eye?* → Manual (visual polish, UX feel)
3. 🔁 *What repeats every release?* → Perfect candidate for automation regression suites

> 📌 **Key takeaway**: Appium sits in the **UI/E2E** layer — it's powerful but should not be the *only* layer.

---

## 3️⃣ Real Devices, Simulators & Emulators 📲 *(15 min)*

```mermaid
graph LR
    A[Testing Environments] --> B[📱 Real Device]
    A --> C[🤖 Emulator - Android]
    A --> D[🍎 Simulator - iOS]
    B --> B1[Real hardware<br/>Most accurate<br/>Slow to scale]
    C --> C1[Runs actual Android OS<br/>virtually<br/>Great for CI/CD]
    D --> D1[Approximates iOS<br/>No real hardware/kernel<br/>Fast, less accurate]
```

| Term | What It Is | Runs Real OS Kernel? | Example |
|---|---|---|---|
| **Real Device** | Physical phone | ✅ Yes | Samsung S23 on your desk |
| **Emulator** | Full virtual Android device | ✅ Yes (Android only) | Android Studio AVD |
| **Simulator** | Approximates iOS behavior | ❌ No | Xcode Simulator |

> 💡 **Golden Rule**: *Android → Emulator (real OS, virtual hardware). iOS → Simulator (approximated behavior, not real OS).*

**Illustrative minimal example** — checking connected environments:
```bash
adb devices
# List of devices attached
# emulator-5554   device      <-- Android Emulator
# R58N4029ABC     device      <-- Real Device (via USB)
```

### ✅ Mini-Activity (Practical, 3 min)
Ask each student to run `adb devices` on the lab machine (with emulator already running) and identify whether the listed device is real or virtual.

---

## 4️⃣ What is Appium? 🤖 *(10 min)*

> **Appium** is an **open-source**, **cross-platform** automation framework for testing Native, Hybrid, and Web mobile apps on Android & iOS.

**Appium's 4 Founding Rules:**
1. 🆓 You shouldn't have to recompile your app to test it
2. 🌍 You shouldn't be locked into one language or framework
3. 🔌 Reuse existing automation APIs (the WebDriver protocol) instead of reinventing
4. 📖 It should be free and open source

| Feature | Why It Matters |
|---|---|
| Cross-platform | Same core concepts for Android & iOS |
| Language-agnostic | Java, Python, JS, C# clients available |
| No source code needed | Works as black-box automation |

---

## 5️⃣ How Appium Works — Architecture Overview 🏗️ *(20 min)*

Appium runs as an **HTTP server** sitting between your test script and the mobile device.

```mermaid
sequenceDiagram
    participant TestScript as Test Script (Java)
    participant AppiumServer as Appium Server (HTTP :4723)
    participant Driver as UiAutomator2 Driver
    participant Device as Real Device / Emulator

    TestScript->>AppiumServer: POST /session (capabilities as JSON)
    AppiumServer->>Driver: Start automation session
    Driver->>Device: Launch App
    Device-->>Driver: App Ready
    Driver-->>AppiumServer: Session ID
    AppiumServer-->>TestScript: Session ID returned

    TestScript->>AppiumServer: findElement(id, "username")
    AppiumServer->>Driver: Translate to native command
    Driver->>Device: Locate UI element
    Device-->>Driver: Element found
    Driver-->>AppiumServer: Element reference
    AppiumServer-->>TestScript: WebElement object
```

```mermaid
graph TB
    subgraph Client Side
    A[Test Script<br/>Java/Python/JS]
    end
    subgraph Appium Server
    B[Appium Server<br/>Node.js HTTP Server<br/>Port 4723]
    C[W3C WebDriver Protocol]
    end
    subgraph Automation Drivers
    D[UiAutomator2 Driver<br/>Android]
    E[XCUITest Driver<br/>iOS]
    end
    subgraph Devices
    F[Real Device / Emulator]
    G[Real Device / Simulator]
    end
    A -->|HTTP Request| B
    B --> C
    C --> D
    C --> E
    D --> F
    E --> G
```

**Key Vocabulary:**

| Term | Meaning |
|---|---|
| **Client** | Your test code using an Appium client library |
| **Server** | Appium server — receives HTTP requests, routes to correct driver |
| **Driver** | Platform-specific automation engine (e.g., UiAutomator2) |
| **Session** | One test run = one session with a unique Session ID |

**Minimal illustrative example** — what a session request conceptually contains:
```json
{
  "platformName": "Android",
  "appium:deviceName": "emulator-5554",
  "appium:automationName": "UiAutomator2",
  "appium:appPackage": "com.google.android.calculator",
  "appium:appActivity": "com.android.calculator2.Calculator"
}
```

### ✅ Mini-Activity (Practical, 5 min)
Draw the architecture diagram from memory on paper/whiteboard, labeling all 4 layers (Client, Server, Driver, Device).

---

## 6️⃣ Mobile App Installation 📥 *(10 min)*

Android apps are packaged as **`.apk`** (Android Package) or **`.aab`** (Android App Bundle).

```mermaid
flowchart LR
    A[.apk / .aab file] -->|adb install app.apk| B[Installed on Device/Emulator]
    B --> C[appPackage identified]
    B --> D[appActivity identified]
```

**Installing manually via ADB:**
```bash
adb install path/to/app.apk
```

> 💡 Appium can also **auto-install** the app for you — just point the `app` capability to the `.apk` path, no manual `adb install` required.

**Uninstalling (useful during testing/demo resets):**
```bash
adb uninstall com.example.shopping
```

---

## 7️⃣ Types of Mobile Apps 📦 *(10 min)*

```mermaid
graph TD
    A[Mobile Apps] --> B[Native Apps 🟢]
    A --> C[Hybrid Apps 🟡]
    A --> D[Mobile Web Apps 🔵]
    B --> B1[Built for one OS<br/>Java/Kotlin or Swift<br/>Full device access]
    C --> C1[Web code inside a<br/>native wrapper<br/>e.g. Ionic, Cordova]
    D --> D1[Runs in mobile browser<br/>No install needed]
```

| Type | Example | Appium Automates via |
|---|---|---|
| Native | WhatsApp, Calculator | UiAutomator2 / XCUITest |
| Hybrid | Many banking apps (WebView) | UiAutomator2 + WebView context switch |
| Web | m.facebook.com in Chrome | Chromedriver (via Appium) |

---
---

## ✅ Checkpoint — Lecture 1

**Quick Recall Quiz (write answers in your lab notebook):**
1. Name 3 challenges unique to mobile testing that don't exist in web testing.
2. In the testing pyramid, which layer runs fastest — Unit Tests or UI/E2E Automation?
3. Why is an Android Emulator considered "more real" than an iOS Simulator?
4. List Appium's 4 founding philosophy rules.
5. In the Appium architecture, what sits between the Test Script and the Device?
6. What ADB command installs an APK manually?
7. Give one real-world example each of Native, Hybrid, and Web mobile apps.

**Practical Checklist:**
- [ ] Ran `adb devices` and correctly identified real vs virtual device
- [ ] Drew the 4-layer Appium architecture diagram from memory
- [ ] Explained the difference between `.apk` and `.aab`

---

### 📎 Coming Up in Lecture 2
**Appium Setup & Tooling** — Setup Possibilities, UiAutomator2 vs Espresso, Important Appium Links, Appium 2.0 Overview & Installation, Installing Appium 2.0 Server, Setup Android Studio, Setup JAVA JDK. *(Practicals 5, 6, 7)*

*End of Lecture 1.*
