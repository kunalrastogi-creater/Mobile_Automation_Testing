# 📱 CSE379: Mobile Automated Testing
## Lecture 6 — Agile Testing Fundamentals
> 🕐 **Duration: 100 minutes | Practical Mode**
> 📘 Maps to: **Practical 15, 16, 17, 18** (Instruction Plan — same topic set, repeated across batches)
> 📚 Reference: *Mastering Advanced Scrum* by Rituraj Patil (BPB Publications)

---

### ⏱️ Time Allocation

| Time | Topic |
|---|---|
| 0–20 min | 🌊 What is Agile? |
| 20–40 min | 🏉 What is Scrum? |
| 40–55 min | 🏃 What is Sprint? |
| 55–75 min | 📖 What is a User Story? |
| 75–95 min | 🔢 How to Give Story Points? |
| 95–100 min | ✅ Checkpoint & Wrap-up |

### 🎯 Lecture Learning Outcomes (CO4)
By the end of this lecture, students will be able to:
- Explain Agile methodology and how it differs from Waterfall
- Describe the Scrum framework and its core roles
- Define a Sprint and its purpose in iterative delivery
- Write a well-formed User Story
- Estimate story points using relative sizing techniques

---
---

## 1️⃣ What is Agile? 🌊 *(20 min)*

**Agile** is an iterative approach to software development where requirements and solutions evolve through collaboration between self-organizing, cross-functional teams — instead of planning everything upfront.

```mermaid
graph LR
    subgraph Waterfall
    A1[Requirements] --> A2[Design] --> A3[Build] --> A4[Test] --> A5[Deploy]
    end
```

```mermaid
graph TD
    subgraph Agile - Iterative Cycles
    B1[Plan] --> B2[Build] --> B3[Test] --> B4[Review] --> B1
    end
```

| Waterfall | Agile |
|---|---|
| One big plan up front | Plan evolves every iteration |
| Testing happens at the end | Testing happens continuously |
| Change is expensive & resisted | Change is expected & welcomed |
| Customer sees the product at the end | Customer sees working software every few weeks |

### 🧭 The 4 Agile Manifesto Values

```mermaid
mindmap
  root((Agile<br/>Manifesto))
    Individuals & Interactions
      over Processes & Tools
    Working Software
      over Comprehensive Documentation
    Customer Collaboration
      over Contract Negotiation
    Responding to Change
      over Following a Plan
```

> 💡 **Why It Matters for Testers**: In Agile, testing isn't a final gate — QA engineers test continuously, alongside development, every sprint. This is exactly why we automate with Appium: fast, repeatable checks that keep pace with rapid iterations.

### 🗣️ Quick Discussion (3 min)
*"Why would a mobile app company prefer Agile over Waterfall, given how fast app stores push updates?"*

---

## 2️⃣ What is Scrum? 🏉 *(20 min)*

**Scrum** is the most widely used **framework** for implementing Agile. It organizes work into fixed-length iterations called Sprints, with defined roles, events, and artifacts.

```mermaid
graph TD
    A[Scrum Framework] --> B[👥 Roles]
    A --> C[📅 Events]
    A --> D[📦 Artifacts]
    B --> B1[Product Owner]
    B --> B2[Scrum Master]
    B --> B3[Development Team]
    C --> C1[Sprint Planning]
    C --> C2[Daily Standup]
    C --> C3[Sprint Review]
    C --> C4[Sprint Retrospective]
    D --> D1[Product Backlog]
    D --> D2[Sprint Backlog]
    D --> D3[Increment]
```

| Role | Responsibility |
|---|---|
| **Product Owner** | Owns the "what" — prioritizes the Product Backlog |
| **Scrum Master** | Removes blockers, coaches the team on Scrum practices |
| **Development Team** | Owns the "how" — designs, builds, and tests the increment |

> 📌 **Analogy**: Think of Scrum like a relay race broken into short laps (Sprints) — the team regroups after every lap to check pace and adjust strategy, instead of running the whole marathon blind.

### ✅ Mini-Activity (5 min)
In groups of 3, assign roles (Product Owner / Scrum Master / Dev Team) and list one responsibility each would have for building a "Calculator App" feature.

---

## 3️⃣ What is Sprint? 🏃 *(15 min)*

A **Sprint** is a fixed, short time-box (commonly 1–4 weeks) during which a Scrum team completes a set amount of work and produces a potentially shippable increment.

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Typical 2-Week Sprint
    section Sprint 5
    Sprint Planning        :done, a1, 2026-08-03, 1d
    Development + Testing  :active, a2, 2026-08-04, 8d
    Sprint Review          : a3, 2026-08-13, 1d
    Sprint Retrospective   : a4, 2026-08-14, 1d
```

| Property | Detail |
|---|---|
| Duration | Fixed (e.g., 2 weeks) — never extended mid-sprint |
| Goal | One clear Sprint Goal, agreed at Sprint Planning |
| Output | A tested, potentially shippable increment |
| Scope changes | Locked once sprint starts — new work goes to *next* sprint |

> ⚠️ **Common Misconception**: A Sprint is not just "2 weeks of coding" — testing is baked in throughout, not bolted on at the end.

---

## 4️⃣ What is a User Story? 📖 *(20 min)*

A **User Story** is a short, plain-language description of a feature from the end-user's perspective.

**Standard Template:**
```
As a <type of user>,
I want <some goal>,
so that <some reason/benefit>.
```

**Illustrative minimal example:**
```
As a shopper,
I want to see the total cart amount update automatically when I add an item,
so that I always know how much I'll be charged before checkout.
```

### ✅ INVEST Criteria for a Good User Story

```mermaid
graph LR
    I[Independent] --> N[Negotiable] --> V[Valuable] --> E[Estimable] --> S[Small] --> T[Testable]
```

| Letter | Meaning |
|---|---|
| **I**ndependent | Can be developed without depending on other stories |
| **N**egotiable | Details can be discussed, not a rigid contract |
| **V**aluable | Delivers real value to the user/customer |
| **E**stimable | Team can reasonably estimate its size |
| **S**mall | Fits within a single sprint |
| **T**estable | Has clear, checkable acceptance criteria |

**Acceptance Criteria example (ties directly to what we'll automate with Appium):**
```
Given the cart has 2 items priced $25 and $5,
When the user views the cart screen,
Then the total amount displayed should be exactly $30.00
```
> 💡 Notice: this acceptance criteria is *exactly* what we automated in Lecture 5 (TC5: Validating Total Amount)! User stories directly drive test cases.

### ✅ Mini-Activity (5 min)
Each student writes one User Story (with acceptance criteria) for a feature of the Calculator app, e.g., "clearing the display."

---

## 5️⃣ How to Give Story Points? 🔢 *(20 min)*

**Story Points** measure the *relative effort/complexity* of a story — not literal hours. Teams commonly use the **Fibonacci-like scale**: 1, 2, 3, 5, 8, 13, 21...

```mermaid
graph LR
    A[1 - Trivial] --> B[2 - Simple] --> C[3 - Moderate] --> D[5 - Complex] --> E[8 - Very Complex] --> F[13+ - Split it up!]
```

| Points | Meaning | Example |
|---|---|---|
| 1 | Trivial change | Update a button's color |
| 2–3 | Simple feature | Add a new form field |
| 5 | Moderate complexity | Add cart total calculation logic |
| 8 | Complex, multiple parts | Full checkout flow with validation |
| 13+ | Too big — split into smaller stories | "Rebuild the entire shopping app" ❌ |

### 🃏 Planning Poker (Popular Estimation Technique)

```mermaid
sequenceDiagram
    participant PO as Product Owner
    participant T as Team Members
    PO->>T: Reads the User Story aloud
    T->>T: Each member privately picks a card (1,2,3,5,8...)
    T->>T: All reveal cards simultaneously
    T->>T: Discuss if estimates differ widely
    T->>PO: Converge on a final story point value
```

> 💡 **Why relative points, not hours?** Different developers work at different speeds — points capture *relative* complexity ("this is about twice as hard as that"), which is more stable than time estimates.

### ✅ Mini-Activity (5 min)
Give students 3 sample user stories (e.g., "Add login button", "Add biometric login", "Migrate entire payment system"). Ask them to individually assign story points, then compare as a class.

---
---

## ✅ Checkpoint — Lecture 6

**Quick Recall Quiz:**
1. Name the 4 values of the Agile Manifesto.
2. List the 3 Scrum roles and one responsibility of each.
3. What happens to scope once a Sprint has started?
4. Write the standard User Story template from memory.
5. What does each letter in INVEST stand for?
6. Why do teams use story points instead of estimating in hours?

**Practical Checklist:**
- [ ] Explained Agile vs Waterfall in your own words
- [ ] Assigned Scrum roles in a group activity
- [ ] Wrote one complete User Story with acceptance criteria
- [ ] Assigned story points to 3 sample stories and justified the reasoning

---

### 📎 Coming Up in Lecture 7
**Sprint Activities & JIRA Basics** — Sprint Planning/Backlog Refinement/Sprint Review/Retrospective, Setup JIRA Trial, Report a New Defect, Search & Update Defects, Report with Environment Value, Link Team Members, Define Components, Report with Label. *(Practicals 19, 20, 21)*

*End of Lecture 6.*
