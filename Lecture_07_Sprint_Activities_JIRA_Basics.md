# 📱 CSE379: Mobile Automated Testing
## Lecture 7 — Sprint Activities & JIRA Basics
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 19, 20, 21** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–20 min | 🔄 Different Sprint Activities |
| 20–30 min | 🛠️ Setup JIRA Trial for Practice (hands-on) |
| 30–45 min | 🐞 Report a New Defect in JIRA (hands-on) |
| 45–60 min | 🔎 Search & Update Defect Information (hands-on) |
| 60–70 min | 🌍 Report Defect with Environment Value |
| 70–80 min | 👥 Report Defect & Link Team Members |
| 80–90 min | 🏷️ Define Components + Report Defect with Label |
| 90–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO4, CO5)
By the end of this lecture, students will be able to:
- Describe the 4 core Sprint activities and when each occurs
- Set up a personal JIRA trial workspace
- Report, search, and update defects in JIRA with complete metadata

---
---

## 1️⃣ Different Sprint Activities 🔄 *(20 min)*

A Sprint isn't just "development time" — it's bookended by structured ceremonies that keep the team aligned.

```mermaid
graph LR
    A[🗓️ Sprint Planning] --> B[⚙️ Daily Work + Backlog Refinement]
    B --> C[👀 Sprint Review]
    C --> D[🔁 Sprint Retrospective]
    D -->|Next Sprint| A
```

| Activity | When | Purpose | Who Attends |
|---|---|---|---|
| **Sprint Planning** | Day 1 of sprint | Decide *what* will be built this sprint & set the Sprint Goal | Whole team |
| **Backlog Refinement** | Ongoing, mid-sprint | Clarify, estimate, and prepare upcoming stories for future sprints | PO + Dev Team |
| **Sprint Review** | Last day of sprint | Demo the completed increment to stakeholders, gather feedback | Whole team + stakeholders |
| **Sprint Retrospective** | After Sprint Review | Reflect on *how* the team worked — what to keep/improve | Whole team (no stakeholders) |

```mermaid
sequenceDiagram
    participant Team
    participant PO as Product Owner
    participant Stake as Stakeholders

    Team->>PO: Sprint Planning - agree on Sprint Goal
    Team->>Team: Backlog Refinement (ongoing)
    Team->>Team: Build + Test the increment
    Team->>Stake: Sprint Review - demo increment
    Stake-->>Team: Feedback
    Team->>Team: Sprint Retrospective - improve process
```

> 💡 **Key distinction**: Sprint Review asks *"did we build the right thing?"* — Sprint Retrospective asks *"did we work the right way?"*

### 🗣️ Quick Discussion (3 min)
*"Why is the Retrospective closed to stakeholders, while the Review is open to them?"* → Retro needs psychological safety for the team to be honest about internal friction.

---

## 2️⃣ Setup JIRA Trial for Practice 🛠️ *(10 min, hands-on)*

```mermaid
flowchart TD
    A[Go to atlassian.com/software/jira] --> B[Sign up for free trial]
    B --> C[Create a new Project]
    C --> D[Choose 'Scrum' template]
    D --> E[Workspace Ready ✅]
```

**Step-by-step:**
1. Visit JIRA's signup page and create a free account (educational email recommended)
2. Click **Create Project → Scrum template**
3. Name your project (e.g., "Shopping App QA")
4. Note your **Project Key** (e.g., `SHOP`) — every ticket will be prefixed with this, like `SHOP-101`

### 🧪 Hands-on Task (5 min)
Every student creates their own JIRA trial project named after their roll number, e.g., `RollNo-CalculatorApp`.

---

## 3️⃣ Report a New Defect in JIRA 🐞 *(15 min, hands-on)*

```mermaid
flowchart LR
    A[Click 'Create'] --> B[Select Issue Type: Bug]
    B --> C[Fill Summary + Description]
    C --> D[Set Priority]
    D --> E[Click 'Create' ✅]
    E --> F[Bug ID Generated: e.g. SHOP-101]
```

**A well-written defect includes:**

| Field | Example |
|---|---|
| **Summary** | "Total amount not updating after removing an item from cart" |
| **Description** | Steps to reproduce, expected vs actual result |
| **Priority** | High / Medium / Low |
| **Issue Type** | Bug |

**Illustrative minimal example — description format:**
```
Steps to Reproduce:
1. Add "Wireless Mouse" ($25) and "USB Cable" ($5) to cart
2. Remove "USB Cable" from cart
3. Observe the Total Amount field

Expected: Total should update to $25.00
Actual: Total still shows $30.00

Environment: Android 14, Emulator Pixel_6_API_34
```

> 📌 **Tester Tip**: A bug report is only as useful as its reproducibility — always include exact steps, expected vs actual, and environment.

### 🧪 Hands-on Task (8 min)
Each student reports one defect for a feature they tested in Lecture 5 (e.g., the total amount bug), following the format above.

---

## 4️⃣ Search & Update Defect Information 🔎 *(15 min, hands-on)*

```mermaid
graph TD
    A[JIRA Search Bar] --> B[Type Issue Key: SHOP-101]
    A --> C[Or use Filters: Status, Assignee, Priority]
    B --> D[Open Issue]
    C --> D
    D --> E[Click Edit]
    E --> F[Update Status/Description/Comments]
    F --> G[Save ✅]
```

**Common update actions:**
- Change **Status**: `To Do → In Progress → In Review → Done`
- Add a **Comment**: e.g., "Confirmed reproducible on real device too"
- Change **Assignee**: hand off to a developer
- Attach a **screenshot/log**

### 🧪 Hands-on Task (8 min)
Each student searches for the defect they just created, moves its status to "In Progress," and adds one comment.

---

## 5️⃣ Report Defect with Environment Value 🌍 *(10 min)*

The **Environment** field records exactly *where* the bug occurred — critical for reproduction.

| Environment Field Example |
|---|
| `Android 14, Pixel 6 Emulator, Appium 2.5, App v3.2.1` |
| `iOS 17, iPhone 14 Real Device, App v3.2.1` |

```mermaid
graph LR
    A[Bug reproduced] --> B{Same on other environments?}
    B -->|Only on Android 14| C[Environment-specific bug]
    B -->|All environments| D[Universal logic bug]
```

> 💡 **Why it matters**: A bug that only appears on one OS version/device is a very different fix priority than one that breaks the app everywhere.

---

## 6️⃣ Report Defect & Link Team Members 👥 *(10 min)*

```mermaid
flowchart LR
    A[Open Defect] --> B[Assignee field]
    B --> C[Search team member name]
    C --> D[Select & Save]
    D --> E[Member notified 🔔]
```

You can also **link** related people/issues:
- **Assignee**: who will fix it
- **Reporter**: who found it (auto-filled, usually you)
- **Watchers**: anyone who wants updates without being assigned
- **Linked Issues**: e.g., "This bug blocks SHOP-102"

---

## 7️⃣ Define Components in Defect + Report with Label 🏷️ *(10 min)*

**Components** group tickets by functional area of the app:

```mermaid
graph TD
    A[Shopping App] --> B[Component: Cart]
    A --> C[Component: Checkout]
    A --> D[Component: Login]
    A --> E[Component: Product List]
```

**Labels** are free-text tags for flexible, cross-cutting grouping:

| Component (structural) | Label (flexible tag) |
|---|---|
| Cart | `regression` |
| Checkout | `ui-bug` |
| Login | `critical-path` |

**Illustrative minimal example:**
```
Summary: Total amount not updating after item removal
Component: Cart
Labels: regression, checkout-flow
```

> 📌 **Rule of thumb**: Use **Components** for "which part of the app" and **Labels** for "what kind of issue/context" — they answer different questions.

### 🧪 Hands-on Task (5 min)
Update your earlier defect ticket to add a Component (e.g., "Cart") and a Label (e.g., "regression").

---
---

## ✅ Checkpoint — Lecture 7

**Quick Recall Quiz:**
1. Name the 4 Sprint activities and one purpose of each.
2. Why is the Sprint Retrospective closed to stakeholders?
3. What 3 things should every good defect description include?
4. What's the difference between Component and Label in JIRA?
5. Name 3 fields you can update after a defect has been created.
6. Why does the Environment field matter for bug triage?

**Practical Checklist:**
- [ ] Created a personal JIRA trial project
- [ ] Reported one complete defect with steps to reproduce
- [ ] Searched for and updated the status of that defect
- [ ] Added an Environment value to the defect
- [ ] Assigned/linked a team member to the defect
- [ ] Added a Component and a Label to the defect

---

### 📎 Coming Up in Lecture 8
**Bug Lifecycle, Advanced Search & Bugzilla** — Valid/Invalid/Rejected Bug Lifecycles, Basic & Advanced JIRA Search, Introduction to Bugzilla, Filing a Bug, Working on Bugzilla Test Server. *(Practicals 22, 23)*

*End of Lecture 7.*
