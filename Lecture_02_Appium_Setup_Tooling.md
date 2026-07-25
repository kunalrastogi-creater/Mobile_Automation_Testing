# 📱 CSE379: Mobile Automated Testing
## Lecture 2 — Appium Setup & Tooling Landscape
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 5, 6, 7** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–10 min | ⚙️ Setup Possibilities |
| 10–20 min | ⚔️ UiAutomator2 vs Espresso Driver |
| 20–25 min | 🔗 Important Appium Links |
| 25–35 min | 🆕 Appium 2.0 Overview & Installation Concepts |
| 35–55 min | ☕ Setup JAVA JDK (hands-on) |
| 55–75 min | 🤖 Setup Android Studio (hands-on) |
| 75–95 min | 🚀 Installing Appium 2.0 Server (hands-on) |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO2)
By the end of this lecture, students will be able to:
- List different ways to set up a mobile test environment
- Choose between UiAutomator2 and Espresso drivers correctly
- Install JAVA JDK, Android Studio, and Appium 2.0 server from scratch
- Verify a fully working automation environment

---
---

## 1️⃣ Setup Possibilities ⚙️ *(10 min)*

Before writing any test, a QA engineer must decide **where** the app will run.

```mermaid
graph TD
    A[Setup Possibilities] --> B[📱 Real Device - USB]
    A --> C[📡 Real Device - Wi-Fi]
    A --> D[🤖 Local Emulator]
    A --> E[☁️ Cloud Device Farm]
```

| Setup | How | Best For |
|---|---|---|
| **Real Device (USB)** | Connect via USB, enable *Developer Options → USB Debugging* | Final sign-off testing |
| **Real Device (Wi-Fi)** | `adb tcpip 5555` then `adb connect <ip>:5555` | Cable-free lab demos |
| **Local Emulator** | Android Studio AVD Manager | Daily dev-cycle testing |
| **Cloud Device Farms** | BrowserStack, Sauce Labs, LambdaTest | Cross-device coverage without buying hardware |

**Illustrative minimal example — connecting a real device over Wi-Fi:**
```bash
# While device is still on USB
adb tcpip 5555
adb connect 192.168.1.42:5555
adb devices
# 192.168.1.42:5555   device
```

---

## 2️⃣ UiAutomator2 vs Espresso Driver ⚔️ *(10 min)*

| Feature | UiAutomator2 | Espresso |
|---|---|---|
| Owner | Appium's default Android driver | Google's native framework, Appium-wrapped |
| App source needed? | ❌ No (black-box) | ✅ Often needed for best results |
| Speed | Good | ⚡ Faster (runs in-process) |
| Sync with app UI | Manual waits sometimes needed | Auto-synchronizes with UI thread |
| Best for | Cross-app / black-box testing | Testing your own app, CI pipelines |
| Capability | `"appium:automationName": "UiAutomator2"` | `"appium:automationName": "Espresso"` |

```mermaid
graph LR
    A{Do you own the<br/>app source code?} -->|No| B[Use UiAutomator2]
    A -->|Yes, and need speed| C[Use Espresso]
    A -->|Not sure| B
```

> 💡 **Rule of thumb for this course**: We use **UiAutomator2** by default — it works black-box, on any installed app, which matches our Calculator/shopping app examples.

---

## 3️⃣ Important Appium Links 🔗 *(5 min)*

| Resource | URL |
|---|---|
| Official Docs | appium.io |
| GitHub Repo | github.com/appium/appium |
| UiAutomator2 Driver Docs | github.com/appium/appium-uiautomator2-driver |
| Appium Inspector | github.com/appium/appium-inspector |
| Client Libraries | appium.io/docs/en/latest/ecosystem/clients/ |

> 📌 **Instructor Tip**: Have students bookmark all 5 links in a shared "Course Resources" browser folder now — they'll come back to these constantly.

---

## 4️⃣ Appium 2.0 Overview & Installation Concepts 🆕 *(10 min)*

```mermaid
graph LR
    subgraph Appium 1.x
    A1[Monolithic Server] --> A2[Drivers bundled inside]
    end
    subgraph Appium 2.0
    B1[Lightweight Core Server] --> B2[Drivers installed separately]
    B1 --> B3[Plugins installed separately]
    end
```

| Appium 1.x | Appium 2.0 |
|---|---|
| All drivers bundled into one install | Drivers installed **on demand** via CLI |
| No plugin system | Supports **Plugins** (e.g., Images, Execute-Driver) |
| `npm install -g appium` = everything | `appium driver install uiautomator2` needed separately |
| Harder to maintain/update individually | Modular — update only what you use |

> 💡 **Analogy**: Appium 1.x is like buying a phone with every app pre-installed. Appium 2.0 is like a clean phone where you install only the apps (drivers) you need.

---

## 5️⃣ Setup JAVA JDK ☕ *(20 min, hands-on)*

```mermaid
flowchart TD
    A[Download JDK 17 LTS] --> B[Run Installer]
    B --> C[Set JAVA_HOME env variable]
    C --> D[Add to PATH]
    D --> E[Verify: java -version]
```

```bash
# Step 1: Download JDK 17 from Adoptium / Oracle
# Step 2: Verify installation
java -version
javac -version
```

```bash
# Windows: System Properties → Environment Variables
JAVA_HOME = C:\Program Files\Java\jdk-17
# Add to PATH: %JAVA_HOME%\bin

# Linux / Mac (~/.bashrc or ~/.zshrc)
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
export PATH=$JAVA_HOME/bin:$PATH
```

> ✅ **Success looks like**: `java -version` prints `openjdk version "17..."`

### 🧪 Hands-on Task (5 min)
Every student installs/verifies JDK 17 on their lab machine and shows the instructor `java -version` output.

---

## 6️⃣ Setup Android Studio 🤖 *(20 min, hands-on)*

```mermaid
flowchart TD
    A[Download Android Studio] --> B[Install SDK Manager Components]
    B --> C[Android SDK Platform-Tools]
    B --> D[Android SDK Build-Tools]
    B --> E[Emulator + System Images]
    C --> F[Set ANDROID_HOME env variable]
    D --> F
    E --> G[Create AVD - Android Virtual Device]
    F --> H[adb devices ✅ works in terminal]
    G --> I[Emulator boots successfully]
```

```bash
# Set environment variables (Linux/Mac)
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Verify
adb version
adb devices
```

**Create an AVD:**
**Android Studio → More Actions → Virtual Device Manager → Create Device** → pick a Pixel profile → choose a system image (e.g., Android 14) → **Finish**.

```bash
# List and launch from terminal
emulator -list-avds
emulator -avd Pixel_6_API_34
```

### 🧪 Hands-on Task (8 min)
Each student creates one AVD and boots it to the home screen. Instructor walks around checking `adb devices` output on each machine.

---

## 7️⃣ Installing Appium 2.0 Server 🚀 *(20 min, hands-on)*

```mermaid
flowchart TD
    A[Install Node.js v16+] --> B[npm install -g appium]
    B --> C[appium driver install uiautomator2]
    C --> D[appium driver list --installed]
    D --> E[appium server started ✅ on :4723]
```

```bash
# Step 1: Verify Node.js
node -v
npm -v

# Step 2: Install Appium globally
npm install -g appium

# Step 3: Verify installation
appium -v

# Step 4: Install the UiAutomator2 driver
appium driver install uiautomator2

# Step 5: Check installed drivers
appium driver list --installed

# Step 6: Start the Appium server
appium
# ➜ Appium REST http interface listener started on 0.0.0.0:4723
```

**Optional but recommended — Appium Doctor (health-checks the whole setup):**
```bash
npm install -g @appium/doctor
appium-doctor --android
```

### 🧪 Hands-on Task (8 min)
Every student starts their own Appium server locally and confirms it's listening on port 4723, keeping the terminal open for next lecture.

---
---

## ✅ Checkpoint — Lecture 2

**Quick Recall Quiz:**
1. Name the 4 setup possibilities for running mobile tests.
2. Which driver should you pick if you don't own the app's source code — UiAutomator2 or Espresso?
3. What is the single biggest architectural change from Appium 1.x to 2.0?
4. Which environment variable points to your Android SDK folder?
5. What CLI command installs the UiAutomator2 driver in Appium 2.0?
6. What port does the Appium server listen on by default?

**Practical Checklist:**
- [ ] `java -version` shows JDK 17
- [ ] `adb devices` shows a running emulator or connected real device
- [ ] `appium -v` runs successfully and the server starts on port 4723
- [ ] `appium driver list --installed` shows `uiautomator2`

---

### 📎 Coming Up in Lecture 3
**Building the Appium Project** — Desired Capabilities, Vendor Prefix, Java Project with Maven, Start Driver Session, Options Class, appPackage/appActivity, Auto-launch Emulator. *(Practicals 8, 9, 10)*

*End of Lecture 2.*
