# 📱 CSE379: Mobile Automated Testing
## Lecture 8 — Bug Lifecycle, Advanced Search & Bugzilla
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 22, 23** (Instruction Plan — same topic set, repeated across batches)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–15 min | ✅ Bug Life Cycle — Valid Defect |
| 15–30 min | ❌ Bug Life Cycle — Invalid Defect |
| 30–45 min | 🔄 Bug Life Cycle — Valid Defect Rejected by Developer |
| 45–55 min | 🔍 Basic Search of JIRA Tickets |
| 55–70 min | 🧮 Advanced Search: Issues and Filters (JQL) |
| 70–80 min | 🗂️ Advanced Search: Different Fields |
| 80–95 min | 🐛 Introduction to Bugzilla + Filing a Bug (hands-on) |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO5)
By the end of this lecture, students will be able to:
- Trace a defect through its full lifecycle, including rejection paths
- Search JIRA tickets using both basic and advanced (JQL) techniques
- Explain Bugzilla's role as an alternative defect-tracking tool and file a bug in it

---
---

## 1️⃣ Bug Life Cycle — Valid Defect ✅ *(15 min)*

Every defect moves through a defined set of states from discovery to closure.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Assigned
    Assigned --> Open
    Open --> InProgress: Developer starts fixing
    InProgress --> Fixed
    Fixed --> Retest: QA retests
    Retest --> Verified: Bug confirmed fixed
    Verified --> Closed
    Closed --> [*]
```

| State | Meaning |
|---|---|
| **New** | Just reported by QA |
| **Assigned** | Triaged and handed to a developer |
| **Open** | Developer acknowledges and begins investigating |
| **In Progress** | Actively being fixed |
| **Fixed** | Developer believes it's resolved |
| **Retest** | QA re-runs the original steps |
| **Verified** | QA confirms the fix works |
| **Closed** | Ticket lifecycle complete |

> 💡 **Golden Rule**: Only the **original reporter (QA)** should close a bug after retesting — a developer marking their own bug "Closed" skips the verification safety net.

### ✅ Mini-Activity (3 min)
Trace the Total Amount bug from Lecture 7 through this lifecycle as a class discussion — what would each state look like for that specific bug?

---

## 2️⃣ Bug Life Cycle — Invalid Defect ❌ *(15 min)*

Not every reported bug is a real defect. Sometimes it's a misunderstanding, a duplicate, or expected behavior.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Assigned
    Assigned --> Invalid: Not reproducible / Not a bug / Duplicate
    Invalid --> Closed
    Closed --> [*]
```

| Reason for "Invalid" | Example |
|---|---|
| **Not Reproducible** | QA can't recreate it after multiple attempts |
| **Not a Bug** | App is working exactly as designed |
| **Duplicate** | Same issue already logged as another ticket |
| **User Error** | Tester misunderstood a feature, not an actual defect |

**Illustrative minimal example:**
```
Bug: "App shows '$25.00' instead of '25.00 USD'"
Developer Response: "This is the designed currency format per spec section 4.2 — Not a Bug."
Status → Invalid → Closed
```

> ⚠️ **Best Practice**: Even an "Invalid" bug should be closed with a clear comment explaining *why* — this avoids the same issue being re-reported later.

---

## 3️⃣ Bug Life Cycle — Valid Defect Rejected by Developer 🔄 *(15 min)*

Sometimes a defect is real, but the developer disagrees it should be fixed *now* — this creates a **rejection + discussion loop**.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Assigned
    Assigned --> Open
    Open --> Rejected: Developer disagrees<br/>with priority/severity
    Rejected --> Reopened: QA/PO pushes back<br/>with evidence
    Reopened --> InProgress
    Rejected --> Deferred: Team agrees to<br/>fix in future release
    InProgress --> Fixed --> Closed
    Deferred --> [*]
    Closed --> [*]
```

| Outcome | What Happens Next |
|---|---|
| **Rejected → Reopened** | QA provides stronger evidence (logs, screenshots, business impact) and reopens |
| **Rejected → Deferred** | Team agrees it's valid but low priority — scheduled for a future sprint |

**Illustrative minimal example — the discussion in comments:**
```
Developer: "This edge case only happens with 50+ cart items — rejecting as low impact."
QA: "Reopening — our analytics show 12% of B2B users regularly add 50+ items."
Status: Rejected → Reopened → In Progress
```

> 📌 **Tester Tip**: A rejection isn't the end — it's a negotiation. Always back up a reopen with data or business impact, not just opinion.

### ✅ Mini-Activity (5 min)
Role-play in pairs: one student is QA defending a "Rejected" bug, the other is the developer explaining the rejection. Reach a resolution (Reopened or Deferred).

---

## 4️⃣ Basic Search of JIRA Tickets 🔍 *(10 min)*

```mermaid
graph LR
    A[JIRA Search Bar] --> B[Type keyword: 'total amount']
    A --> C[Type Issue Key: SHOP-101]
    A --> D[Use Quick Filters: My Issues / Recently Updated]
```

| Basic Search Method | Use Case |
|---|---|
| Free-text search | Finding by keyword in summary/description |
| Issue Key lookup | Jumping straight to a known ticket (e.g., `SHOP-101`) |
| Quick Filters | "My Open Issues," "Recently Updated" |

---

## 5️⃣ Advanced Search: Issues and Filters (JQL) 🧮 *(15 min)*

**JQL (JIRA Query Language)** lets you build precise, reusable searches.

```mermaid
flowchart LR
    A[Issue Navigator] --> B[Switch to JQL mode]
    B --> C[Write Query]
    C --> D[Run Search]
    D --> E[Save as Filter ⭐]
```

**Illustrative minimal JQL examples:**
```sql
-- All open bugs assigned to me
assignee = currentUser() AND status = "Open"

-- High priority bugs reported this week
priority = High AND created >= startOfWeek()

-- Bugs in the Cart component, not yet closed
component = "Cart" AND status != "Closed"
```

**Saving as a reusable Filter:**
1. Run your JQL query
2. Click **Save as → Filter**
3. Name it (e.g., "My Weekly High-Priority Bugs")
4. Pin it to your dashboard for quick daily access

### 🧪 Hands-on Task (5 min)
Each student writes and runs one JQL query filtering bugs by their own username and a status of their choice.

---

## 6️⃣ Advanced Search: Different Fields 🗂️ *(10 min)*

JQL can filter by nearly any field on a ticket:

| Field | Example Query |
|---|---|
| `labels` | `labels = "regression"` |
| `component` | `component = "Checkout"` |
| `reporter` | `reporter = "prof.sharma"` |
| `fixVersion` | `fixVersion = "v3.3.0"` |
| `created` / `updated` | `updated >= -7d` (last 7 days) |

**Combining multiple fields:**
```sql
component = "Cart" AND labels = "regression" AND status = "Open" ORDER BY priority DESC
```

> 💡 **Why it matters**: As a project accumulates hundreds of tickets, well-crafted JQL is the difference between finding your bug in seconds vs. scrolling for 20 minutes.

---

## 7️⃣ Introduction to Bugzilla + Filing a Bug 🐛 *(15 min, hands-on)*

**Bugzilla** is another popular open-source defect-tracking tool — conceptually similar to JIRA but with a lighter, form-based interface, common in open-source projects.

```mermaid
graph LR
    A[JIRA] -.similar concept.-> B[Bugzilla]
    A --> A1[Agile-focused<br/>Sprint boards<br/>Commercial + free tiers]
    B --> B1[Defect-tracking focused<br/>No built-in Sprint boards<br/>Free & open-source]
```

| Feature | JIRA | Bugzilla |
|---|---|---|
| Focus | Full Agile project management | Pure defect/bug tracking |
| Sprint boards | ✅ Built-in | ❌ Not built-in |
| Cost | Free tier + paid tiers | Fully free, open-source |
| Common Use | Enterprise Agile teams | Open-source projects (e.g., Mozilla, Eclipse) |

### Filing a Bug in Bugzilla — Step by Step:

```mermaid
flowchart TD
    A[Log into Bugzilla Test Server] --> B[Click 'New' / 'File a Bug']
    B --> C[Select Product & Component]
    C --> D[Enter Summary]
    D --> E[Enter Detailed Description]
    E --> F[Set Severity: Blocker/Critical/Major/Minor]
    F --> G[Submit Bug ✅]
```

**Illustrative minimal example:**
```
Product: ShoppingApp
Component: Cart
Summary: Total amount not updating after item removal
Severity: Major
Description:
  Steps to Reproduce:
  1. Add 2 items to cart
  2. Remove 1 item
  3. Total does not recalculate
  Expected: Total updates to reflect remaining item
  Actual: Total remains unchanged
```

### 🧪 Hands-on Task (8 min)
Students log into a shared/practice Bugzilla test server and file the same defect they reported in JIRA (Lecture 7), comparing the two interfaces.

---
---

## ✅ Checkpoint — Lecture 8

**Quick Recall Quiz:**
1. Draw the valid-defect lifecycle from "New" to "Closed."
2. Give 2 valid reasons a bug might be marked "Invalid."
3. What are the two possible outcomes after a defect is "Rejected"?
4. Write one JQL query that finds all open bugs assigned to you.
5. Name 3 fields (besides status) that JQL can filter on.
6. Name one key difference between JIRA and Bugzilla.

**Practical Checklist:**
- [ ] Traced a bug through the full valid-defect lifecycle
- [ ] Identified an example of an "Invalid" bug and explained why
- [ ] Practiced a Rejected → Reopened discussion scenario
- [ ] Ran at least one JQL query and saved it as a Filter
- [ ] Filed a bug in Bugzilla's test server

---

### 📎 Coming Up Next
**Practical 24 is a Test (MCQ-based, industry-certification aligned)** — no new lecture content; it evaluates Lectures 1–8.

**Lecture 9** will then cover **Other Mobile Testing Tools** — Katalon Studio, Espresso, Robotium, Selendroid. *(Practicals 25, 26, 27, 28)*

*End of Lecture 8.*
