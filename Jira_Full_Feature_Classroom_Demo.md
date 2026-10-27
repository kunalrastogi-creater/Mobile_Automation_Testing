# Jira Full-Feature Classroom Demonstration
## ShopSmart E-commerce Platform — Instructor Practical Guide

**Course:** Agile Software Development / Software Project Management / Software Testing
**Tool:** Jira Cloud (Scrum project)  **Running project:** ShopSmart (`SHOP`)
**Format:** 3 sessions × ~2 hours (can be compressed to one full-day workshop)
**Companion file:** *Jira Practical Workbook* (student-facing exercises, viva questions)

> **How this guide relates to the Workbook.** The Workbook teaches the core flow (project → stories → sprint → bug → JQL). This guide is the **instructor's live-demo script** that extends it to the *whole* Jira toolset: hierarchy, tasks and sub-tasks, linking, components, versions, workflows, boards, reports, roadmap, dashboards, automation and administration — with diagrams for every major idea and a ready-to-import project so you never type 54 work items in front of the class.

> **Viewing tip.** The diagrams are separate `.svg` files in the `assets/` folder next to this file, and there are Mermaid diagrams inline. Open this file in **VS Code (Markdown Preview)**, **Typora**, **Obsidian**, **GitHub/GitLab**, or any viewer that renders images. Keep the `assets/` folder beside the `.md`. To project a diagram full-screen, open its `.svg` in a browser.

---

## Contents

0. [Kit contents, prerequisites and session plan](#part-0--kit-contents-prerequisites-and-session-plan)
1. [Feature coverage map](#part-1--feature-coverage-map-what-this-demo-shows)
2. [The big picture: project, hierarchy and sprints](#part-2--the-big-picture-project-hierarchy-and-sprints)
3. [Create the project and tour the interface](#part-3--create-the-project-and-tour-the-interface)
4. [Configure the project: components, labels, versions, fields](#part-4--configure-the-project-components-labels-versions-fields)
5. [Epics](#part-5--epics)
6. [User stories, acceptance criteria and story points](#part-6--user-stories-acceptance-criteria-and-story-points)
7. [Tasks and sub-tasks](#part-7--tasks-and-sub-tasks)
8. [Linking work items](#part-8--linking-work-items)
9. [Backlog refinement and estimation](#part-9--backlog-refinement-and-estimation)
10. [Run a Sprint: plan, board, daily scrum, review, retrospective](#part-10--run-a-sprint)
11. [Bugs and the defect life cycle](#part-11--bugs-and-the-defect-life-cycle)
12. [Workflows and board columns](#part-12--workflows-and-board-columns)
13. [Roadmap / Timeline and Releases](#part-13--roadmap--timeline-and-releases)
14. [Reports and dashboards](#part-14--reports-and-dashboards)
15. [Search, JQL and filters](#part-15--search-jql-and-filters)
16. [Collaboration features](#part-16--collaboration-features)
17. [Automation](#part-17--automation)
18. [Administration overview](#part-18--administration-overview-demo-only)
19. [Student assignment, rubric and viva](#part-19--student-assignment-rubric-and-viva)
20. [Appendices](#appendices)

---

## Part 0 — Kit contents, prerequisites and session plan

### 0.1 What is in the kit

```text
ShopSmart_Jira_Classroom_Demo/
├── Jira_Full_Feature_Classroom_Demo.md     ← this guide
├── shopsmart_jira_import.csv               ← 54 work items, ready to import (optional shortcut)
└── assets/
    ├── 01_work_item_hierarchy.svg
    ├── 02_shopsmart_project_map.svg
    ├── 03_sprint_roadmap.svg
    ├── 04_scrum_framework.svg
    ├── 05_scrum_board.svg
    ├── 06_bug_workflow.svg
    ├── 07_sprint_reports.svg
    ├── 08_jira_ui_map.svg
    └── 09_backlog_view.svg
```

### 0.2 Prerequisites checklist (do this the day before)

- [ ] An Atlassian account and a Jira Cloud site you administer (Free plan is enough for most parts; see 0.3).
- [ ] 2–3 extra accounts or invited users so you can show **assignment, mentions and notifications** between people (Free plan allows a limited number of users).
- [ ] A **dry run** of Parts 3–10 in a throw-away project. Atlassian updates menus often; screenshots and labels in this guide describe the common Jira Cloud layout, and your site may use slightly different wording (for example “issue” vs “work item”).
- [ ] Decide **how you will create data**: type it live (Parts 5–7) or import the CSV (Part 7.5) and *walk through* what was created.
- [ ] Browser zoom at 125–150 % and a second window logged in as a “student” user.
- [ ] Optional: Confluence or a whiteboard page for the retrospective; a GitHub/Bitbucket repository for the development-panel demo.

### 0.3 Choose the project type before you start

Jira Cloud offers two project styles. The choice decides which features you can demonstrate.

| Capability | Company-managed (classic) | Team-managed |
|---|---|---|
| Who configures it | Jira administrator (schemes) | Project administrator |
| **Components** | ✅ Available | ❌ Not supported (use Labels) |
| **Versions / Releases** | ✅ Full support | Basic releases support |
| Custom workflows | ✅ Shared workflow schemes | ✅ Per project, simpler editor |
| Issue-type / screen / field schemes | ✅ | Simplified, per project |
| Best for this class | **Yes — demonstrates every feature** | Good for a quick start |

> **Recommendation:** use a **company-managed Scrum** project so that Components, Versions and workflow administration (Parts 4, 12, 13, 18) can all be shown. If your site only allows team-managed projects, everything still works except Components; use Labels instead and show Components from screenshots. Check your plan’s limits (users, storage, automation runs) on the Atlassian pricing page before class.

> **Terminology note.** Atlassian is gradually renaming “issue” to **“work item”**. This guide uses *work item* and *issue* interchangeably. A **ticket** is simply an informal word for either.

### 0.4 Three-session plan

```mermaid
flowchart LR
    S1["SESSION 1 (2 h)<br/>Structure<br/>Parts 2-9<br/>Project, Epics, Stories,<br/>Tasks, Sub-tasks, Links,<br/>Estimation"]
    S2["SESSION 2 (2 h)<br/>Execution<br/>Parts 10, 12-14<br/>Sprint, Board, Daily Scrum,<br/>Review, Retro, Roadmap,<br/>Releases, Reports"]
    S3["SESSION 3 (2 h)<br/>Quality and Insight<br/>Parts 11, 15-19<br/>Bugs, Workflow, JQL,<br/>Dashboards, Automation,<br/>Admin, Assessment"]
    S1 --> S2 --> S3
```

| Session | Minutes | Content | Parts |
|---|--:|---|---|
| **1 Structure** | 15 | Agile/Scrum recap, project vision, hierarchy diagram | 2 |
| | 15 | Create project, interface tour | 3 |
| | 15 | Components, labels, versions | 4 |
| | 40 | Epics, stories, acceptance criteria, tasks, sub-tasks, links | 5–8 |
| | 25 | Planning-poker estimation, backlog ranking | 9 |
| | 10 | Wrap-up and student mini-task | — |
| **2 Execution** | 10 | Recap, review backlog | — |
| | 45 | Sprint planning → start → board → *simulated* daily scrums → complete | 10 |
| | 15 | Workflow and board columns | 12 |
| | 20 | Roadmap and Releases | 13 |
| | 20 | Reports and dashboards | 14 |
| | 10 | Review + retrospective discussion | 10 |
| **3 Quality** | 40 | Bugs, three defect scenarios, retest | 11 |
| | 30 | Basic search, JQL, filters, subscriptions | 15 |
| | 15 | Collaboration and automation | 16–17 |
| | 10 | Admin overview | 18 |
| | 25 | Student presentations / viva | 19 |

> **Teaching tip — “sprint in a box”.** A real Sprint lasts 1–4 weeks; your class does not. Create Sprint 1 with a **custom** duration (today → tomorrow or next week), run three 5-minute *role-played* Daily Scrums, then **Complete sprint** in class. Use the sample charts in Part 14 to explain what a real two-week burndown looks like.

---

## Part 1 — Feature coverage map (what this demo shows)

Tick each feature as you demonstrate it. Every row is a real Jira capability demonstrated with ShopSmart data.

| # | Jira feature | Demonstrated in | Done |
|--:|---|---|:-:|
| 1 | Project creation, key, template, project type | Part 3 | ☐ |
| 2 | Navigation: sidebar, Create, search, Filters, Dashboards | Part 3 | ☐ |
| 3 | **Epics** (multiple), Epic colour, dates, progress | Part 5 | ☐ |
| 4 | **User stories**, description, acceptance criteria | Part 6 | ☐ |
| 5 | **Story points** and estimation (planning poker) | Parts 6, 9 | ☐ |
| 6 | **Tasks** (technical enablers) | Part 7 | ☐ |
| 7 | **Sub-tasks** and progress roll-up | Part 7 | ☐ |
| 8 | **Bugs** with steps, expected/actual, environment | Part 11 | ☐ |
| 9 | Priority, assignee, reporter, due date | Parts 6, 11 | ☐ |
| 10 | **Components** and **Labels** | Part 4 | ☐ |
| 11 | **Linking** (blocks, relates, duplicates, clones) | Part 8 | ☐ |
| 12 | Backlog view, ranking by drag-and-drop, Epic panel | Part 9 | ☐ |
| 13 | **Sprints**: create, plan, start, goal, complete | Part 10 | ☐ |
| 14 | **Scrum board**: columns, swimlanes, quick filters, WIP limits | Part 10, 12 | ☐ |
| 15 | Flag an impediment, daily scrum, blocked work | Part 10 | ☐ |
| 16 | Sprint review and retrospective | Part 10 | ☐ |
| 17 | **Workflow**: statuses, transitions, resolutions | Parts 11, 12 | ☐ |
| 18 | **Timeline / Roadmap** | Part 13 | ☐ |
| 19 | **Releases / versions**, fix version, release notes | Part 13 | ☐ |
| 20 | **Reports**: sprint report, burndown, velocity, CFD | Part 14 | ☐ |
| 21 | **Dashboards** and gadgets | Part 14 | ☐ |
| 22 | **Basic search**, **JQL**, saved **filters**, subscriptions | Part 15 | ☐ |
| 23 | Comments, @mentions, watchers, attachments, activity | Part 16 | ☐ |
| 24 | Notifications, time tracking / work log | Part 16 | ☐ |
| 25 | **Bulk change**, export | Part 15–16 | ☐ |
| 26 | **Automation** rules | Part 17 | ☐ |
| 27 | Permissions, roles, issue types, screens, custom fields | Part 18 | ☐ |
| 28 | Integrations (Confluence, GitHub/Bitbucket, Slack) | Part 18 | ☐ |
| 29 | CSV **import** of work items | Part 7.5 | ☐ |

---

## Part 2 — The big picture: project, hierarchy and sprints

### 2.1 Scenario

**ShopSmart** is an online shop where customers register, browse and search products, fill a cart, apply coupons, pay, and track orders. The team delivers it in **four 2-week Sprints**.

### 2.2 The Jira hierarchy

![Jira work-item hierarchy](assets/01_work_item_hierarchy.svg)

*Figure 1 — A Project contains Epics; Epics contain Stories, Tasks and Bugs; those contain Sub-tasks. A Sprint is a separate time-box that selects items from any Epic.*

```mermaid
flowchart TD
    P["PROJECT<br/>ShopSmart (SHOP)"]
    P --> E1["EPIC E1<br/>User Account Management"]
    P --> E2["EPIC E2<br/>Product Catalog and Search"]
    P --> E3["EPIC E3<br/>Shopping Cart Management"]
    P --> E4["EPIC E4<br/>Checkout and Payment"]
    P --> E5["EPIC E5<br/>Order Tracking and History"]
    E3 --> S1["STORY E3-S1<br/>Add products to cart"]
    E3 --> T1["TASK E3-T1<br/>Design cart database schema"]
    E3 --> B1["BUG B1<br/>Cart shows wrong quantity"]
    S1 --> ST1["Sub-task<br/>Add button and loading state"]
    S1 --> ST2["Sub-task<br/>Validate availability"]
    T1 --> ST3["Sub-task<br/>Draft ER diagram"]
    B1 --> ST4["Sub-task<br/>Retest on Chrome and Edge"]
    classDef epic fill:#6554C0,color:#fff,stroke:#6554C0
    classDef story fill:#2E9E6B,color:#fff,stroke:#2E9E6B
    classDef task fill:#2F7DE1,color:#fff,stroke:#2F7DE1
    classDef bug fill:#D93F2F,color:#fff,stroke:#D93F2F
    classDef sub fill:#00A3BF,color:#fff,stroke:#00A3BF
    class E1,E2,E3,E4,E5 epic
    class S1 story
    class T1 task
    class B1 bug
    class ST1,ST2,ST3,ST4 sub
```

### 2.3 Hierarchy rules to say out loud

| Level | Work-item type | Typically contains | Key points |
|---|---|---|---|
| Container | **Project** | All work items, boards, settings | Has a unique **key** (`SHOP`) used in every work-item key (`SHOP-12`). |
| Above Epic (optional) | **Initiative** | Epics | Only on higher plan tiers; do not rely on it in a Free-plan class. |
| Level 1 | **Epic** | Stories, Tasks, Bugs | A large goal that usually spans several Sprints. |
| Level 0 | **Story** · **Task** · **Bug** | Sub-tasks | Story = user value. Task = technical/enabling work. Bug = defect. |
| Level −1 | **Sub-task** | Nothing | A small piece of its parent; can be assigned separately. |
| *(not a level)* | **Sprint** | Selected Stories/Tasks/Bugs | A **time-box**, not a parent. Epics are *not* inside Sprints. |

> **Important design decision — why Tasks are not placed under Stories.** The Workbook’s plan lists “Tasks under a Story”. In standard Jira Cloud hierarchy a Story, Task and Bug sit at the **same level** (all children of an Epic) and only **Sub-tasks** can sit beneath them. So this kit uses the two patterns Jira teams actually use:
>
> * **Pattern A — Story → Sub-tasks.** The development, UI, API and test work for a Story are its **Sub-tasks** (example: `E3-S1` has 5 sub-tasks).
> * **Pattern B — Epic → Task → Sub-tasks.** Technical work with no direct user value (database design, test data, sandbox set-up) is a **Task** under the Epic and is **linked** to the Story it enables (“blocks”).
>
> Ask the class: *“Is it user-visible value? → Story. Technical work that enables value? → Task. Something broken? → Bug. A small step of any of these? → Sub-task.”*

### 2.4 The complete ShopSmart plan

![ShopSmart project map](assets/02_shopsmart_project_map.svg)

*Figure 2 — 5 Epics, 15 Stories with points and Sprint allocation, plus the Tasks and Bugs that sit under each Epic.*

| Sprint | Goal | Stories (points) | Total |
|---|---|---|--:|
| Sprint 1 | Customers can discover products by browsing, searching and filtering. | E2-S1 Browse products (3); E2-S2 Search products (5); E2-S3 Filter by category and price (3) | 11 |
| Sprint 2 | Customers can sign in and manage a shopping cart. | E1-S1 Customer registration (5); E1-S2 Customer sign-in (3); E3-S1 Add products to cart (3); E3-S2 Update and remove cart items (3) | 14 |
| Sprint 3 | Customers can apply a coupon and pay in the test environment. | E4-S1 Apply a discount coupon (5); E4-S2 Pay for an order (8) | 13 |
| Sprint 4 | Customers can view and track orders and manage their profile. | E1-S3 Manage customer profile (3); E4-S3 Send order confirmation email (3); E5-S1 View order history (3); E5-S2 Track an order (5) | 14 |
| Backlog | (not planned yet) | E3-S3 Save cart between visits (5); E5-S3 Cancel an order (5) | 10 |

> Epics span Sprints: **E1** appears in Sprints 2 and 4, **E4** in Sprints 3 and 4. Two stories (10 points) stay in the Product Backlog to show unplanned work.

### 2.5 Scrum in one picture

![Scrum framework mapped to Jira](assets/04_scrum_framework.svg)

*Figure 3 — Scrum artifacts (green) and events (teal) with the Jira feature that supports each. Backlog Refinement is continuous work, not a formal event.*

---

## Part 3 — Create the project and tour the interface

### Step 3.1 — Create the project

1. Sign in to Jira Cloud and open **Projects → Create project** (or **+ Create project** from the Projects menu).
2. Choose the **Software development** category and the **Scrum** template.
3. When asked, choose **Company-managed** (see 0.3). If your site offers only team-managed, continue and note which features differ.
4. Enter:
   - **Name:** `ShopSmart — E-commerce Platform`
   - **Key:** `SHOP`
   - **Access:** private / limited, appropriate for the class.
5. Click **Create**.

**Verify:** The sidebar shows *Backlog* and *Board* (or *Active sprints*). The first work item you create will be `SHOP-1`.

> **Say:** “The project key becomes the prefix of every work item. Keys never change, so choose them carefully.”

### Step 3.2 — Tour the interface

![Jira navigation map](assets/08_jira_ui_map.svg)

*Figure 4 — Wireframe of the Jira Cloud layout with numbered callouts.*

| # | Where | What to show |
|--:|---|---|
| 1 | **Create** button (top bar) | Opens the “Create work item” form. Keyboard shortcut: press `c`. |
| 2 | **Search** box | Quick search by key or text; “View all work items” leads to advanced search. |
| 3 | **Filters** and **Dashboards** menus | Saved searches and shared dashboards (Parts 14–15). |
| 4 | Project header / sidebar | Shows project name, type (company- or team-managed). |
| 5 | **Timeline / Roadmap** | Epics on a time axis (Part 13). |
| 6 | **Backlog** | Product Backlog + Sprint planning (Parts 9–10). |
| 7 | **Board / Active sprints** | The Scrum board (Part 10). |
| 8 | **Reports** | Burndown, velocity, etc. (Part 14). |
| 9 | **Releases** / **Components** | Versions and project areas (Parts 4, 13). |
| 10 | **Project settings** | Workflows, fields, permissions, automation (Parts 12, 17, 18). |
| 11 | A **card** on the board | Click to open the work-item panel. |
| 12 | **Work-item panel fields** | Type, status, assignee, reporter, priority, parent, sprint, story points, labels, components, fix version, links, attachments, time tracking. |

> Not every sidebar item appears in every project or plan; items such as *Calendar*, *Forms*, *Goals* or *Code* depend on your site’s configuration. Mention them, but you do not need them for this practical.

---

## Part 4 — Configure the project: components, labels, versions, fields

Do this **before** creating work so the fields can be filled while you create items.

### Step 4.1 — Components (functional areas)

1. Open **Project settings → Components → Create component** (company-managed).
2. Create six components: `User Account`, `Product Catalog`, `Shopping Cart`, `Checkout`, `Payment`, `Order Tracking`.
3. Optionally set a **Component lead** and *Default assignee*.

> **Say:** “A *Component* is a managed, project-level category such as a subsystem. It can auto-assign work. A *Label* is a free-form tag shared across the site.”

| | Component | Label |
|---|---|---|
| Scope | One project | Site-wide |
| Created by | Admin / project admin (managed list) | Anyone, by typing |
| Extras | Lead, default assignee | None |
| Typical use | Subsystem (`Shopping Cart`) | Cross-cutting tag (`regression`, `release-1-2`) |

### Step 4.2 — Labels (agree on naming)

Agree on lower-case, hyphenated labels: `regression`, `cart`, `tech-enabler`, `testing`, `data`, `coupon`, `search`, `cross-browser`. Show that typing a new label creates it instantly — and why inconsistent spelling (`Regression`, `regresion`) fragments searches.

### Step 4.3 — Versions (releases)

1. Open **Releases** (or **Project settings → Versions**).
2. Create two versions: `v0.1 beta` (planned end of Sprint 2) and `v1.0` (end of Sprint 4). Add start and release dates.

### Step 4.4 — Check the fields

Open **Project settings → Issue types** and **Fields/Screens** (admin) and confirm these exist on the create form: *Summary, Description, Priority, Assignee, Reporter, Labels, Components, Fix versions, Story point estimate, Sprint, Parent/Epic, Environment (Bug), Attachment, Original estimate / time tracking*. If one is missing, show how the administrator would add it (Part 18).

---

## Part 5 — Epics

### Step 5.1 — Create the five Epics

For each Epic: **Create → Work type: Epic → Summary → Description → Create**.

| Teaching ID | Epic summary | Description (goal) | Suggested key |
|---|---|---|---|
| E1 | User Account Management | Customers can register, sign in, and manage their profiles. | `SHOP-1` |
| E2 | Product Catalog and Search | Customers can browse, search, and filter products. | `SHOP-2` |
| E3 | Shopping Cart Management | Customers can add, update, and remove cart items. | `SHOP-3` |
| E4 | Checkout and Payment | Customers can place orders and pay securely. | `SHOP-4` |
| E5 | Order Tracking and History | Customers can view order status and past orders. | `SHOP-5` |

> Jira generates the keys. The “suggested key” is what you will see if you create them first, in this order, in a fresh project.

### Step 5.2 — Make Epics visible

1. Open an Epic and set a **start date** and **due date** (used by the Timeline in Part 13).
2. Pick an **Epic colour** if the field is available.
3. Open the **Backlog** and click **Epics** in the left panel to show the Epic panel and its progress bars (Figure 5 in Part 9).

**Verify:** Five Epics are listed. Progress bars show 0 % because no child is Done yet.

> **Say:** “An Epic is *not* a Sprint. It is a goal that can take several Sprints. Epic progress is calculated from the status of its children.”

---

## Part 6 — User stories, acceptance criteria and story points

### Step 6.1 — Create a Story

1. **Create → Work type: Story.**
2. **Summary:** `Customer registration`
3. **Description:** the user-story sentence, then the acceptance criteria as a checklist.
4. Set **Parent** (or **Epic Link**) to `User Account Management`.
5. Set **Priority** = High, **Story point estimate** = 5, **Component** = `User Account`.
6. Click **Create**.

Template to paste into the description:

```text
As a customer, I want to create an account so that I can shop using my personal profile.

Acceptance criteria
- [ ] Required fields are validated.
- [ ] A valid registration creates an account.
- [ ] Duplicate email addresses are handled clearly.
- [ ] Passwords are handled securely.
```

> **Say — INVEST check.** A good story is **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall, **T**estable. Acceptance criteria make it testable.

### Step 6.2 — All ShopSmart stories (copy-ready)

Create two or three Stories live; the rest can be imported (Part 7.5) or assigned to students as practice.

#### E1 - User Account Management  (`SHOP-1`)

**E1-S1 - Customer registration** (`SHOP-6`, 5 pts, Sprint 2, High priority)

> As a customer, I want to create an account so that I can shop using my personal profile.

Acceptance criteria:
- [ ] Required fields are validated.
- [ ] A valid registration creates an account.
- [ ] Duplicate email addresses are handled clearly.
- [ ] Passwords are handled securely.

**E1-S2 - Customer sign-in** (`SHOP-7`, 3 pts, Sprint 2, High priority)

> As a registered customer, I want to sign in so that I can access my account.

Acceptance criteria:
- [ ] Valid credentials allow sign-in.
- [ ] Invalid credentials show a safe error message.
- [ ] The session or token is handled securely.

**E1-S3 - Manage customer profile** (`SHOP-8`, 3 pts, Sprint 4, Medium priority)

> As a signed-in customer, I want to update my name and delivery address so that my orders reach me.

Acceptance criteria:
- [ ] The customer can edit name and address.
- [ ] Invalid values are rejected with clear messages.
- [ ] Saved changes persist after sign-out and sign-in.

#### E2 - Product Catalog and Search  (`SHOP-2`)

**E2-S1 - Browse products** (`SHOP-9`, 3 pts, Sprint 1, High priority)

> As a customer, I want to browse products so that I can discover items to buy.

Acceptance criteria:
- [ ] Product cards show name and price.
- [ ] Selecting a product opens its details.
- [ ] Unavailable products are clearly identified.

**E2-S2 - Search products** (`SHOP-10`, 5 pts, Sprint 1, High priority)

> As a customer, I want to search by product name so that I can find an item quickly.

Acceptance criteria:
- [ ] Matching products are displayed.
- [ ] No-match searches show a helpful message.
- [ ] Search input is handled safely.

**E2-S3 - Filter by category and price** (`SHOP-11`, 3 pts, Sprint 1, Medium priority)

> As a customer, I want to filter products by category and price so that I can narrow my choices.

Acceptance criteria:
- [ ] Selecting a category shows only matching products.
- [ ] The price-range filter includes both boundary values.
- [ ] Clearing filters restores the full list.

#### E3 - Shopping Cart Management  (`SHOP-3`)

**E3-S1 - Add products to cart** (`SHOP-12`, 3 pts, Sprint 2, High priority)

> As a customer, I want to add a product to my cart so that I can purchase it later.

Acceptance criteria:
- [ ] An available product can be added.
- [ ] The selected quantity is displayed correctly.
- [ ] The cart total reflects the quantity.
- [ ] Unavailable products cannot be added.

**E3-S2 - Update and remove cart items** (`SHOP-13`, 3 pts, Sprint 2, High priority)

> As a customer, I want to change quantities or remove items so that my cart reflects what I intend to buy.

Acceptance criteria:
- [ ] Quantity can be updated within allowed limits.
- [ ] Removing an item updates the cart.
- [ ] Totals are recalculated correctly.

**E3-S3 - Save cart between visits** (`SHOP-14`, 5 pts, Backlog, Medium priority)

> As a customer, I want my cart saved so that I do not lose items when I refresh or return later.

Acceptance criteria:
- [ ] The cart persists after a page refresh.
- [ ] The cart is restored after sign-in.
- [ ] Items that became unavailable are flagged.

#### E4 - Checkout and Payment  (`SHOP-4`)

**E4-S1 - Apply a discount coupon** (`SHOP-15`, 5 pts, Sprint 3, High priority)

> As a customer, I want to apply a valid coupon so that I can receive an eligible discount.

Acceptance criteria:
- [ ] A valid coupon applies the correct discount.
- [ ] Expired or invalid coupons are rejected with an explanation.
- [ ] Minimum order conditions are enforced.

**E4-S2 - Pay for an order** (`SHOP-16`, 8 pts, Sprint 3, Highest priority)

> As a customer, I want to pay online so that I can complete my purchase.

Acceptance criteria:
- [ ] The customer sees the final payable amount.
- [ ] Payment success creates or confirms the order.
- [ ] Payment failure is handled without falsely showing success.
- [ ] Sensitive payment data is handled by the approved payment provider.

**E4-S3 - Send order confirmation email** (`SHOP-17`, 3 pts, Sprint 4, Medium priority)

> As a customer, I want an email confirming my order so that I have a record of my purchase.

Acceptance criteria:
- [ ] The email is sent only after successful payment.
- [ ] It contains order ID, items and total.
- [ ] It contains no sensitive payment data.

#### E5 - Order Tracking and History  (`SHOP-5`)

**E5-S1 - View order history** (`SHOP-18`, 3 pts, Sprint 4, Medium priority)

> As a customer, I want to see my previous orders so that I can review my purchases.

Acceptance criteria:
- [ ] Only the signed-in customer's orders are shown.
- [ ] Each order shows its ID, date, total and status.
- [ ] Empty history is handled clearly.

**E5-S2 - Track an order** (`SHOP-19`, 5 pts, Sprint 4, Medium priority)

> As a customer, I want to view my order status so that I know its progress.

Acceptance criteria:
- [ ] The current status is displayed.
- [ ] Status changes are reflected according to the update rules.
- [ ] Customers cannot view another customer's order.

**E5-S3 - Cancel an order** (`SHOP-20`, 5 pts, Backlog, Low priority)

> As a customer, I want to cancel an order that has not shipped so that I can change my mind.

Acceptance criteria:
- [ ] Cancel is available only before shipping.
- [ ] A cancelled order shows its new status.
- [ ] The refund process is triggered.


**Verify:** Open Epic `User Account Management`; the Story appears as a child work item.

---

## Part 7 — Tasks and sub-tasks

### Step 7.1 — Create a Task (technical enabler)

1. **Create → Work type: Task.**
2. **Summary:** `Design cart database schema`
3. **Parent:** `Shopping Cart Management` (the Epic).
4. **Component:** `Shopping Cart`, **Label:** `tech-enabler`, **Priority:** High.
5. **Create.**

### Step 7.2 — Add Sub-tasks to the Task

1. Open the Task `SHOP-23`.
2. Click **Create sub-task** (or **Add child work item → Sub-task**).
3. Create: `Draft entity-relationship diagram` and `Review schema with the team`.
4. Assign them to different people.

**Verify:** The parent shows a **progress bar** that grows as sub-tasks reach Done.

### Step 7.3 — Add Sub-tasks to the Story (Pattern A)

Open Story `E3-S1 Add products to cart` (`SHOP-12`) and create five sub-tasks:

| Sub-task | Skill | Suggested assignee |
|---|---|---|
| Add button and loading state | Front-end | Developer 1 |
| Show success and error feedback | Front-end | Developer 1 |
| Validate product availability in cart API | Back-end | Developer 2 |
| Calculate quantity and subtotal | Back-end | Developer 2 |
| Write add-to-cart test cases | Testing | Tester |

> **Say:** “The Story is *what the customer gets*. Its sub-tasks are *how the team delivers it*. The Story is Done only when the acceptance criteria are met and every sub-task is Done.”

### Step 7.4 — Task vs Sub-task vs Story vs Bug

| Question | Answer |
|---|---|
| Can a sub-task have its own sub-tasks? | No. Sub-tasks are the lowest level. |
| Can a sub-task move to a different Sprint than its parent? | Normally it follows its parent; sprint planning is done at Story/Task/Bug level. |
| Do sub-tasks carry story points? | Usually not. Estimate the parent Story. |
| Can a Bug have sub-tasks? | Yes (for example *Analyse*, *Fix*, *Retest*). |
| Where does a “Task” fit under a Story? | It does not; **link** it to the Story (Part 8). |

### Step 7.5 — Shortcut: import the whole project from CSV (optional)

Use this when you want all 54 work items to exist before class.

1. Open **Project settings → Import** or **Settings (⚙) → System → External system import → CSV** (location varies; you need the permission to import).
2. Upload `shopsmart_jira_import.csv`.
3. Choose the project `SHOP`. When asked for field mapping, map:

| CSV column | Jira field |
|---|---|
| Issue ID | *Work item id* (used only to build relationships) |
| Parent ID | *Parent* (links stories/tasks/bugs to Epics and sub-tasks to their parents) |
| Issue Type | Work type (Epic, Story, Task, Bug, Sub-task) |
| Summary, Description, Priority | same-named fields |
| Labels, Component | Labels, Components |
| Story point estimate | Story point estimate |
| Sprint | Sprint (sprints are created if they do not exist) |
| Environment | Environment |

4. Run the import, then verify the counts: **5 Epics, 15 Stories, 5 Tasks, 5 Bugs, 24 Sub-tasks = 54**.

> **Caution.** Import screens differ by Jira version and project type (the parent/epic mapping in particular). **Test the import in a scratch project first.** Components and Sprints may need to exist first. If the relationships do not map, you can still import the flat list and set Parents with **Bulk change** (Part 16). Because relationships come from the *Issue ID → Parent ID* columns, import order is not important, but Jira normally assigns keys in file order, so the keys in the register below will usually match yours — always trust the keys Jira actually shows.

### Step 7.6 — Full work-item register (all 54 items)

| # | Key | Type | Teaching ID | Summary | Parent | Sprint | Pts | Priority | Component |
|--:|---|---|---|---|---|---|--:|---|---|
| 1 | SHOP-1 | Epic | E1 | User Account Management | - | spans Sprints | - | Medium | - |
| 2 | SHOP-2 | Epic | E2 | Product Catalog and Search | - | spans Sprints | - | Medium | - |
| 3 | SHOP-3 | Epic | E3 | Shopping Cart Management | - | spans Sprints | - | Medium | - |
| 4 | SHOP-4 | Epic | E4 | Checkout and Payment | - | spans Sprints | - | Medium | - |
| 5 | SHOP-5 | Epic | E5 | Order Tracking and History | - | spans Sprints | - | Medium | - |
| 6 | SHOP-6 | Story | E1-S1 | Customer registration | SHOP-1 | Sprint 2 | 5 | High | User Account |
| 7 | SHOP-7 | Story | E1-S2 | Customer sign-in | SHOP-1 | Sprint 2 | 3 | High | User Account |
| 8 | SHOP-8 | Story | E1-S3 | Manage customer profile | SHOP-1 | Sprint 4 | 3 | Medium | User Account |
| 9 | SHOP-9 | Story | E2-S1 | Browse products | SHOP-2 | Sprint 1 | 3 | High | Product Catalog |
| 10 | SHOP-10 | Story | E2-S2 | Search products | SHOP-2 | Sprint 1 | 5 | High | Product Catalog |
| 11 | SHOP-11 | Story | E2-S3 | Filter by category and price | SHOP-2 | Sprint 1 | 3 | Medium | Product Catalog |
| 12 | SHOP-12 | Story | E3-S1 | Add products to cart | SHOP-3 | Sprint 2 | 3 | High | Shopping Cart |
| 13 | SHOP-13 | Story | E3-S2 | Update and remove cart items | SHOP-3 | Sprint 2 | 3 | High | Shopping Cart |
| 14 | SHOP-14 | Story | E3-S3 | Save cart between visits | SHOP-3 | Backlog | 5 | Medium | Shopping Cart |
| 15 | SHOP-15 | Story | E4-S1 | Apply a discount coupon | SHOP-4 | Sprint 3 | 5 | High | Checkout |
| 16 | SHOP-16 | Story | E4-S2 | Pay for an order | SHOP-4 | Sprint 3 | 8 | Highest | Payment |
| 17 | SHOP-17 | Story | E4-S3 | Send order confirmation email | SHOP-4 | Sprint 4 | 3 | Medium | Checkout |
| 18 | SHOP-18 | Story | E5-S1 | View order history | SHOP-5 | Sprint 4 | 3 | Medium | Order Tracking |
| 19 | SHOP-19 | Story | E5-S2 | Track an order | SHOP-5 | Sprint 4 | 5 | Medium | Order Tracking |
| 20 | SHOP-20 | Story | E5-S3 | Cancel an order | SHOP-5 | Backlog | 5 | Low | Order Tracking |
| 21 | SHOP-21 | Task | E1-T1 | Select authentication approach and review security checklist | SHOP-1 | Sprint 2 | - | High | User Account |
| 22 | SHOP-22 | Task | E2-T1 | Seed product catalog with sample data | SHOP-2 | Sprint 1 | - | Medium | Product Catalog |
| 23 | SHOP-23 | Task | E3-T1 | Design cart database schema | SHOP-3 | Sprint 2 | - | High | Shopping Cart |
| 24 | SHOP-24 | Task | E3-T2 | Prepare cart test data and test plan | SHOP-3 | Sprint 2 | - | Medium | Shopping Cart |
| 25 | SHOP-25 | Task | E4-T1 | Set up payment provider sandbox account | SHOP-4 | Sprint 3 | - | High | Payment |
| 26 | SHOP-26 | Bug | B1 | Cart displays an incorrect product quantity | SHOP-3 | Sprint 2 | - | High | Shopping Cart |
| 27 | SHOP-27 | Bug | B2 | Coupon does not apply to every product | SHOP-4 | Backlog | - | Medium | Checkout |
| 28 | SHOP-28 | Bug | B3 | Cart clears after page refresh | SHOP-3 | Backlog | - | High | Shopping Cart |
| 29 | SHOP-29 | Bug | B4 | Search fails when the query contains special characters | SHOP-2 | Sprint 1 | - | High | Product Catalog |
| 30 | SHOP-30 | Bug | B5 | Product image is broken on Safari | SHOP-2 | Backlog | - | Low | Product Catalog |
| 31 | SHOP-31 | Sub-task | E1-S1-a | Add name and email fields to registration form | SHOP-6 | (with parent) | - | Medium | - |
| 32 | SHOP-32 | Sub-task | E1-S1-b | Add password field and validation messages | SHOP-6 | (with parent) | - | Medium | - |
| 33 | SHOP-33 | Sub-task | E1-S1-c | Validate registration input on the server | SHOP-6 | (with parent) | - | Medium | - |
| 34 | SHOP-34 | Sub-task | E1-S1-d | Hash and store password securely | SHOP-6 | (with parent) | - | Medium | - |
| 35 | SHOP-35 | Sub-task | E1-S1-e | Write registration test cases | SHOP-6 | (with parent) | - | Medium | - |
| 36 | SHOP-36 | Sub-task | E1-T1-a | Compare two authentication options | SHOP-21 | (with parent) | - | Medium | - |
| 37 | SHOP-37 | Sub-task | E1-T1-b | Complete security checklist | SHOP-21 | (with parent) | - | Medium | - |
| 38 | SHOP-38 | Sub-task | E2-S2-a | Add search field to the header | SHOP-10 | (with parent) | - | Medium | - |
| 39 | SHOP-39 | Sub-task | E2-S2-b | Display search results and no-match message | SHOP-10 | (with parent) | - | Medium | - |
| 40 | SHOP-40 | Sub-task | E2-S2-c | Implement search API with input sanitising | SHOP-10 | (with parent) | - | Medium | - |
| 41 | SHOP-41 | Sub-task | E2-S2-d | Test matching and no-match queries | SHOP-10 | (with parent) | - | Medium | - |
| 42 | SHOP-42 | Sub-task | E2-T1-a | Prepare product data file | SHOP-22 | (with parent) | - | Medium | - |
| 43 | SHOP-43 | Sub-task | E2-T1-b | Write and run the import script | SHOP-22 | (with parent) | - | Medium | - |
| 44 | SHOP-44 | Sub-task | E3-S1-a | Add button and loading state | SHOP-12 | (with parent) | - | Medium | - |
| 45 | SHOP-45 | Sub-task | E3-S1-b | Show success and error feedback | SHOP-12 | (with parent) | - | Medium | - |
| 46 | SHOP-46 | Sub-task | E3-S1-c | Validate product availability in cart API | SHOP-12 | (with parent) | - | Medium | - |
| 47 | SHOP-47 | Sub-task | E3-S1-d | Calculate quantity and subtotal | SHOP-12 | (with parent) | - | Medium | - |
| 48 | SHOP-48 | Sub-task | E3-S1-e | Write add-to-cart test cases | SHOP-12 | (with parent) | - | Medium | - |
| 49 | SHOP-49 | Sub-task | E3-T1-a | Draft entity-relationship diagram | SHOP-23 | (with parent) | - | Medium | - |
| 50 | SHOP-50 | Sub-task | E3-T1-b | Review schema with the team | SHOP-23 | (with parent) | - | Medium | - |
| 51 | SHOP-51 | Sub-task | E3-T2-a | Create test products including out-of-stock items | SHOP-24 | (with parent) | - | Medium | - |
| 52 | SHOP-52 | Sub-task | E3-T2-b | Write the cart test plan | SHOP-24 | (with parent) | - | Medium | - |
| 53 | SHOP-53 | Sub-task | E4-T1-a | Register sandbox account | SHOP-25 | (with parent) | - | Medium | - |
| 54 | SHOP-54 | Sub-task | E4-T1-b | Store sandbox keys in the secrets vault | SHOP-25 | (with parent) | - | Medium | - |

---

## Part 8 — Linking work items

Hierarchy answers “what contains what”. **Links** answer “how are these related?”

### Step 8.1 — Create links

1. Open `SHOP-23` *Design cart database schema*.
2. Click **Link work item** (🔗).
3. Choose **blocks** → select `SHOP-12` *Add products to cart* → **Link**.
4. Open `SHOP-12`: it now shows **“is blocked by SHOP-23”**.

Repeat for:

| From | Link type | To | Why |
|---|---|---|---|
| `SHOP-23` Design cart schema | **blocks** | `SHOP-12` Add to cart | Story cannot finish before the schema exists |
| `SHOP-26` B1 Cart quantity bug | **relates to** | `SHOP-12` Add to cart | Bug affects this story |
| `SHOP-28` B3 Cart clears on refresh | **relates to** | `SHOP-14` Save cart between visits | Missing/failed requirement |
| (a duplicate bug you create live) | **duplicates** | `SHOP-26` | Show duplicate handling |
| `SHOP-25` Payment sandbox | **blocks** | `SHOP-16` Pay for an order | Cannot test payment without it |

### Step 8.2 — Link types

| Link type | Meaning | Classroom example |
|---|---|---|
| blocks / is blocked by | One item must finish first | Schema blocks the cart story |
| relates to | Loose association | Bug relates to the affected story |
| duplicates / is duplicated by | Same problem reported twice | Two testers file the same bug |
| clones / is cloned by | Copy of another item | Clone a test-case sub-task |
| causes / is caused by *(if enabled)* | Root-cause tracking | Bug caused by a schema change |

> Available link types are an administrator setting; yours may differ.

**Show a flagged impediment:** on the board, right-click a blocked card → **Add flag**. Flags make blockers visible at the Daily Scrum (Part 10).

---

## Part 9 — Backlog refinement and estimation

![Backlog view](assets/09_backlog_view.svg)

*Figure 5 — Backlog view: Epic panel, versions, a Sprint section and the Product Backlog below it.*

### Step 9.1 — Rank the backlog

1. Open **Backlog**.
2. **Drag** rows up and down: order = priority (this is Jira’s *rank*).
3. Click an **Epic** in the left panel to filter the backlog to that Epic.
4. Use the **search / quick filters** at the top to find work.

### Step 9.2 — Refinement checklist (say it, then show it)

- [ ] Is the Story small enough for one Sprint? If not, **split** it.
- [ ] Are acceptance criteria present and testable?
- [ ] Are dependencies linked (Part 8)?
- [ ] Has the team estimated it?

### Step 9.3 — Planning Poker (live class activity, 15 min)

1. Read the Story aloud (for example `E4-S2 Pay for an order`).
2. Every student chooses a card: **1, 2, 3, 5, 8, 13, 21** — *simultaneously*.
3. Reveal. The highest and lowest explain their assumptions.
4. Discuss risks (payment provider? failure paths?) and re-vote.
5. Type the agreed value into **Story point estimate**.

| Story | Agreed points | Why |
|---|--:|---|
| Browse products | 3 | Straightforward UI + API |
| Search products | 5 | Includes safe input handling |
| Add products to cart | 3 | UI + simple logic |
| Apply a discount coupon | 5 | Rules and validation |
| Pay for an order | 8 | External provider, failure handling |

> **Say:** “Story points measure relative size — effort, complexity and uncertainty — **not hours**. Two teams’ points cannot be compared.”

### Step 9.4 — Capacity and Sprint commitment

Rule of thumb for Sprint 1 with no history: pick **10–14 points**. After a few Sprints, use the Velocity chart (Part 14) instead of guessing.

---

## Part 10 — Run a Sprint

### Step 10.1 — Create and plan Sprint 1

1. In **Backlog**, click **Create sprint**.
2. Click the Sprint’s **⋯ → Edit sprint** and name it `Sprint 1 - Product Discovery`.
3. Drag these into the Sprint: `E2-S1 Browse products` (3), `E2-S2 Search products` (5), `E2-S3 Filter by category and price` (3), `E2-T1 Seed product catalog` and bug `B4 Search fails on special characters`.
4. Check the **points counter** (expected: 11 points of stories).
5. Click **Start sprint** and fill in:
   - **Sprint name:** `Sprint 1 - Product Discovery`
   - **Duration:** 2 weeks — or **Custom** for a class demo (see the “sprint in a box” tip in 0.4)
   - **Start/End date**
   - **Sprint goal:** *Customers can discover products by browsing, searching and filtering.*

> **Say — Sprint Planning has three questions:** Why is this Sprint valuable? What can be done? How will the chosen work get done?

### Step 10.2 — Use the board

![Sprint board](assets/05_scrum_board.svg)

*Figure 6 — A Sprint 2 board, grouped by Story, with sub-task cards, assignee avatars and a WIP limit.*

1. Open **Board** (or **Active sprints**).
2. **Drag a card** from *To Do* to *In Progress*; show the status change in the work item.
3. **Group by** (Swimlanes): choose *Stories* → cards group under their parent Story.
4. **Quick filters:** *Only my work items*, *Recently updated*, and create a *Bugs* quick filter with JQL `issuetype = Bug`.
5. **Board settings → Columns:** rename/add columns (see Part 12) and set a **WIP limit** (for example max 4 In Progress). Drag a fifth card in and show the column turn red.
6. **Flag** a card as an impediment.
7. Open a card, **log work** and add a **comment**.

### Step 10.3 — Daily Scrum (role-play, 5 minutes × 3)

Student teams stand at the board. Each member answers: *What helps us move toward the Sprint Goal? What is blocking us? What do we change today?* (The Scrum Guide does **not** require the “yesterday/today/blockers” script; it only requires inspecting progress toward the Sprint Goal and adapting the plan. Mention this.) Move a card after each round so the board changes visibly.

### Step 10.4 — Complete the Sprint

1. Move finished Stories to **Done** (Story is Done only when acceptance criteria are met).
2. Click **Complete sprint**.
3. Choose where **unfinished** work goes: the next Sprint or the Product Backlog.
4. Open the **Sprint report** (Part 14).

### Step 10.5 — Sprint Review

Demonstrate the **working Increment** (the product behaviour, not the Jira board). Ask a “stakeholder” student for feedback; capture changes as new backlog items.

### Step 10.6 — Sprint Retrospective

Use *Start / Stop / Continue* in a Confluence page, whiteboard or Jira comment:

| Start | Stop | Continue |
|---|---|---|
| Testing APIs earlier | Starting too many cards at once | Daily board hygiene |

Turn one improvement into a **Task** in the next Sprint (“Add API tests to the definition of Done”). Retrospective actions that never become work items rarely happen.

### Step 10.7 — Plan Sprints 2–4

Repeat Steps 10.1–10.4 or show them pre-built (import). Suggested goals:

| Sprint | Goal |
|---|---|
| Sprint 2 | Customers can sign in and manage a shopping cart. |
| Sprint 3 | Customers can apply a coupon and pay in the test environment. |
| Sprint 4 | Customers can view and track orders and manage their profile. |

Only **one** Sprint is active at a time per board (unless your plan/configuration allows more); future Sprints stay *planned*.

---

## Part 11 — Bugs and the defect life cycle

### Step 11.1 — Report a Bug

1. **Create → Work type: Bug.**
2. Fill in the fields (copy from the cards below).
3. Set **Priority**, **Component**, **Labels**, **Environment**, **Parent** (Epic), and attach a screenshot.
4. **Assignee:** the developer. **Reporter:** the tester.
5. Add a comment with an **@mention**: *“@Dev please check the quantity returned by the cart API.”*

**What a good bug report contains:** a precise summary, preconditions, numbered steps, **expected** result, **actual** result, environment (OS, browser, build), evidence (screenshot/log) and severity/priority. No passwords or card numbers.

### Step 11.2 — The five bug cards

**B1 (`SHOP-26`) - Cart displays an incorrect product quantity**  
Scenario: A - Valid defect | Priority: High | Component: Shopping Cart | Label: `regression` | Parent: SHOP-3  
Environment: Windows 11; Google Chrome; ShopSmart staging; Build 1.2.0; Desktop computer

```text
Precondition: the product is available and the customer can open the cart.
Steps to reproduce:
1. Open the ShopSmart application.
2. Select an available product.
3. Add two units to the cart.
4. Open the cart page.

Expected result: The cart displays quantity 2.
Actual result:   The cart displays quantity 1.
```

**B2 (`SHOP-27`) - Coupon does not apply to every product**  
Scenario: B - Invalid defect (Not a Bug) | Priority: Medium | Component: Checkout | Label: `coupon` | Parent: SHOP-4  
Environment: Windows 11; Google Chrome; ShopSmart staging; Build 1.2.0; Desktop computer

```text
Precondition: coupon SAVE10 exists and the cart has two different products.
Steps to reproduce:
1. Add product X and product Y to the cart.
2. Apply coupon SAVE10 at checkout.
3. Compare the discount on each line.

Expected result: Coupon discounts every product (tester assumption).
Actual result:   Only product X is discounted. NOTE: the approved requirement says SAVE10 applies to selected products only.
```

**B3 (`SHOP-28`) - Cart clears after page refresh**  
Scenario: C - Valid defect initially rejected | Priority: High | Component: Shopping Cart | Label: `regression` | Parent: SHOP-3  
Environment: Windows 11; Google Chrome; ShopSmart staging; Build 1.2.0; Desktop computer

```text
Precondition: the customer is signed in.
Steps to reproduce:
1. Add any available product to the cart.
2. Refresh the browser page.
3. Open the cart.

Expected result: The cart still contains the product (approved requirement for E3-S3).
Actual result:   The cart is empty.
```

**B4 (`SHOP-29`) - Search fails when the query contains special characters**  
Scenario: Extra - security-flavoured defect | Priority: High | Component: Product Catalog | Label: `search` | Parent: SHOP-2  
Environment: Windows 11; Microsoft Edge; ShopSmart staging; Build 1.2.0; Desktop computer

```text
Precondition: the catalog contains products.
Steps to reproduce:
1. Open the search box.
2. Enter the text: shoes' OR 1=1 --
3. Press Enter.

Expected result: A safe "no results" message or valid results are displayed.
Actual result:   An error page is displayed.
```

**B5 (`SHOP-30`) - Product image is broken on Safari**  
Scenario: Extra - low priority cosmetic defect | Priority: Low | Component: Product Catalog | Label: `cross-browser` | Parent: SHOP-2  
Environment: macOS; Safari; ShopSmart staging; Build 1.2.0; Laptop

```text
Precondition: use Safari on macOS.
Steps to reproduce:
1. Open the product listing.
2. Look at the first product card.

Expected result: The product image is displayed.
Actual result:   A broken-image icon is displayed.
```


> **Severity vs Priority.** *Severity* = impact on the product (set by testers). *Priority* = how soon it should be fixed (set by the Product Owner/team). Jira’s *Priority* field holds priority; many teams add a custom *Severity* field.

### Step 11.3 — The bug life cycle

![Bug workflow](assets/06_bug_workflow.svg)

*Figure 7 — One workflow, three classroom scenarios. Colours show Jira status categories.*

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress : A - developer starts
    InProgress --> ReadyForRetest : A - fix delivered
    ReadyForRetest --> Closed : A - retest passes
    ReadyForRetest --> Reopened : retest fails
    Open --> Rejected : B - not a bug
    Rejected --> Reopened : C - tester disputes with evidence
    Reopened --> InProgress : defect confirmed
    Closed --> [*]
    Rejected --> [*]
```

### Step 11.4 — Role-play the three scenarios

| Scenario | Bug | What happens in Jira | Lesson |
|---|---|---|---|
| **A — Valid defect** | `SHOP-26` Cart shows quantity 1 | Open → In Progress (dev) → Ready for Retest → tester verifies → Closed (resolution *Done*) | Normal fix-and-verify loop |
| **B — Invalid defect** | `SHOP-27` Coupon not on every product | Developer checks the approved requirement, adds a comment with the evidence, transitions to Rejected with resolution *Won’t Do* / *Not a Bug* (or your equivalent) | “Not a Bug” only when behaviour is genuinely correct |
| **C — Valid defect initially rejected** | `SHOP-28` Cart clears on refresh | Dev rejects as “expected” → tester comments with requirement `SHOP-14` + screen recording → team agrees → **Reopened** → fixed → retested → Closed | Rejection is not proof; resolve disagreements with requirements and evidence |

Students play Tester / Developer / Product Owner and perform each transition in Jira, writing a comment at every step.

### Step 11.5 — Related bug features to show

- **Link** the bug to the affected Story (Part 8).
- **Duplicate:** create a second report of `SHOP-26`, then link it **duplicates** and close it as Duplicate.
- **Sub-tasks on a bug:** *Analyse*, *Fix*, *Retest on Chrome and Edge*.
- **Bug quick filter** and **swimlane** for bugs on the board.
- **Regression label** → JQL `labels = regression` (Part 15).

---

## Part 12 — Workflows and board columns

A **workflow** is the set of **statuses** and allowed **transitions** a work item moves through. A **board column** groups one or more statuses.

### Step 12.1 — View the workflow

1. **Project settings → Workflows** (or open the *Status* dropdown on a card to see allowed transitions).
2. Open the **diagram** view. Note statuses and arrows.

### Step 12.2 — Extend the bug workflow (demo)

1. Edit the workflow used by **Bug** (administrator, or project admin where allowed).
2. **Add status:** `Ready for Retest` (category *In Progress*), `Rejected` (category *Done*), `Reopened` (category *To Do*).
3. **Add transitions:** Open → In Progress; In Progress → Ready for Retest; Ready for Retest → Closed (retest passes); Ready for Retest → Reopened (retest fails); Open → Rejected; Rejected → Reopened.
4. **Publish** the workflow.

Then map statuses to columns: **Board → ⋯ → Board settings → Columns**, drag the new statuses into *In Review* (Ready for Retest) and *Done* (Rejected, Closed).

### Step 12.3 — Concepts to explain

| Term | Meaning | Example |
|---|---|---|
| Status | Where the item is | In Progress |
| Status category | To Do / In Progress / Done (drives reports and `statusCategory` in JQL) | Rejected is *Done* |
| Transition | Allowed move between statuses | Ready for Retest → Closed |
| Resolution | **Why** it is finished | Done, Won’t Do, Duplicate, Cannot Reproduce |
| Condition / validator / post function | Rules on transitions | Only the Reporter may close a Bug |

> **Say:** “A *column on the board* is a view; the *status* is the data.” Column ≠ completion unless the status is in the *Done* category.

---

## Part 13 — Roadmap / Timeline and Releases

### Step 13.1 — Timeline

![Sprint roadmap](assets/03_sprint_roadmap.svg)

*Figure 8 — Epics across four Sprints with two planned releases.*

1. Open **Timeline** (Roadmap).
2. Show Epics as bars; expand an Epic to see child Stories.
3. Drag a bar edge to change an Epic’s start/due date.
4. Turn on **Sprints** and **Versions** overlays if available.
5. Add a dependency line between two items (links appear on the timeline).

Mermaid version of the same plan (example dates):

```mermaid
gantt
    title ShopSmart - four Sprint plan (example dates)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Sprints
    Sprint 1 Product Discovery   :s1, 2026-11-02, 14d
    Sprint 2 Sign-in and Cart    :s2, after s1, 14d
    Sprint 3 Checkout            :s3, after s2, 14d
    Sprint 4 Orders and Profile  :s4, after s3, 14d
    section Epics
    E2 Product Catalog and Search :done, e2, 2026-11-02, 14d
    E1 User Accounts (part 1)     :e1a, 2026-11-16, 14d
    E3 Shopping Cart              :e3, 2026-11-16, 14d
    E4 Checkout and Payment (1)   :e4a, 2026-11-30, 14d
    E1 User Accounts (part 2)     :e1b, 2026-12-14, 14d
    E4 Checkout and Payment (2)   :e4b, 2026-12-14, 14d
    E5 Order Tracking             :e5, 2026-12-14, 14d
    section Releases
    v0.1 beta                     :milestone, r1, 2026-11-27, 0d
    v1.0                          :milestone, r2, 2026-12-25, 0d
```

### Step 13.2 — Assign a Fix version

1. Open `SHOP-12` and set **Fix version** = `v0.1 beta`.
2. Do the same for all Stories and Bugs planned for the beta (in bulk — Part 16).
3. For defects found in a build, set **Affects version** to show which release contains the bug.

### Step 13.3 — Release a version

1. Open **Releases** → `v0.1 beta`.
2. Show the **work-item list**, progress and any **unresolved** items.
3. Click **Release**. Jira asks what to do with unfinished items (move them to the next version or ignore).
4. Open the **release notes** page (a generated summary by work type).

> **Say:** “The Increment is *potentially releasable* each Sprint; a *Version* is how Jira records what ships in which release.”

---

## Part 14 — Reports and dashboards

### Step 14.1 — Scrum reports

![Sprint reports](assets/07_sprint_reports.svg)

*Figure 9 — Sample Burndown (left) and Velocity (right) charts. Sample data for teaching.*

Open **Reports** and show what is available for your project type (names may vary):

| Report | Question it answers | Teaching point |
|---|---|---|
| **Sprint report** | What was completed / not completed? | Review meeting evidence |
| **Burndown chart** | Are we on track to finish the Sprint’s work? | Flat line = nothing reached Done |
| **Burnup chart** | How much work is done vs. total scope? | Shows scope changes clearly |
| **Velocity chart** | How many points does the team complete per Sprint? | Use for forecasting |
| **Cumulative flow diagram** | Where does work pile up? | Bottlenecks (e.g., In Review) |
| **Epic / Release burndown** | When will this Epic/version finish? | Forecast beyond one Sprint |

Reading the sample charts: the actual burndown (red) ends at **3 points**, matching the velocity chart where Sprint 2 *committed 14 but completed 11*. The unfinished 3 points move to the next Sprint or backlog and are **not** counted as velocity.

> **Say:** “Story points burn **only when a Story is Done**. A burndown that stays flat then drops suddenly signals work started but not finished.”

### Step 14.2 — Build a dashboard

1. **Dashboards → Create dashboard** → name it `ShopSmart — Project Health`.
2. **Add gadget** and add:

| Gadget | Configure with | Shows |
|---|---|---|
| **Filter results** | Filter `ShopSmart — Open High-Priority Bugs` (Part 15) | Bug list |
| **Pie chart** | Project = SHOP, statistic = Status | Work by status |
| **Pie chart** | Statistic = Component or Priority | Where the work/defects are |
| **Created vs Resolved** | Project = SHOP, last 30 days | Are we closing bugs faster than finding them? |
| **Sprint burndown / Sprint health** | Board = SHOP board | Live Sprint progress |
| **Assigned to me** | — | Personal work list |

3. Share the dashboard with the class (**⋯ → Edit permissions**).

---

## Part 15 — Search, JQL and filters

### Step 15.1 — Basic search

1. **Filters → Search work items** (set to **Basic**).
2. Choose *Project = ShopSmart*, *Type = Bug*, *Priority = High*, *Status category ≠ Done*.
3. Open a result; use **Columns** to add Component, Labels, Fix version.

### Step 15.2 — Switch to JQL

Switch to **JQL**. A query is **field operator value**, combined with `AND` / `OR`, ending with optional `ORDER BY`.

#### A. Structure and hierarchy

```sql
project = SHOP AND issuetype = Epic
```
```sql
project = SHOP AND parent = SHOP-3
```
```sql
project = SHOP AND issuetype in subTaskIssueTypes()
```
```sql
project = SHOP AND issuetype in (Story, Task, Bug) AND parent IS EMPTY
```

> `parent = SHOP-3` returns the Epic’s children in current Jira Cloud. Older projects may need `"Epic Link" = SHOP-3`.

#### B. Sprints and backlog

```sql
project = SHOP AND sprint in openSprints()
```
```sql
project = SHOP AND sprint in closedSprints() AND statusCategory = Done
```
```sql
project = SHOP AND sprint IS EMPTY AND issuetype != Epic AND statusCategory != Done ORDER BY Rank
```
```sql
project = SHOP AND "Story point estimate" >= 5
```

#### C. Bugs and quality

```sql
project = SHOP AND issuetype = Bug AND priority in (High, Highest) AND resolution = Unresolved ORDER BY priority DESC, created ASC
```
```sql
project = SHOP AND issuetype = Bug AND created >= -7d
```
```sql
project = SHOP AND labels = regression
```
```sql
project = SHOP AND component = "Shopping Cart" AND issuetype = Bug
```
```sql
project = SHOP AND issueLinkType = Blocks
```

#### D. People and time

```sql
project = SHOP AND assignee = currentUser() AND statusCategory != Done
```
```sql
project = SHOP AND assignee IS EMPTY AND issuetype in (Story, Task, Bug)
```
```sql
project = SHOP AND updated >= -2d ORDER BY updated DESC
```
```sql
project = SHOP AND status CHANGED TO Done AFTER -7d
```
```sql
project = SHOP AND duedate < now() AND statusCategory != Done
```

#### E. Releases and text

```sql
project = SHOP AND fixVersion = "v0.1 beta"
```
```sql
project = SHOP AND text ~ "cart"
```
```sql
project = SHOP AND summary ~ "coupon" ORDER BY created DESC
```

> If a query errors, check: project key, field name (for example *Story point estimate* vs *Story Points*), quotation marks around values containing spaces, and whether the value exists (Jira suggests values as you type).

### Step 15.3 — Save, share and subscribe

1. Run `project = SHOP AND issuetype = Bug AND priority in (High, Highest) AND statusCategory != Done ORDER BY priority DESC`.
2. **Save as** → `ShopSmart — Open High-Priority Bugs`.
3. **Share/Details** → set viewers (project or group).
4. **⋯ → Subscribe** → send daily at 08:00 to the QA group.
5. Re-open it from **Filters → Starred / My filters**.
6. Use it as the source of a **dashboard gadget** (Part 14) and a **board quick filter**.

### Step 15.4 — Act on results

- **Bulk change:** in results, **⋯ → Bulk change** to set Fix version, assign, add a label, or transition many items at once.
- **Export:** **Export** → CSV (Excel/Sheets) for evidence or reports.

### JQL operators (cheat sheet)

| Operator | Meaning |
|---|---|
| `=` / `!=` | equals / does not equal |
| `>` `>=` `<` `<=` | comparison (numbers, dates) |
| `IN (...)` / `NOT IN (...)` | one of / none of |
| `~` / `!~` | contains text / does not contain |
| `IS EMPTY` / `IS NOT EMPTY` | field has no value / has a value |
| `AND` `OR` `NOT` | combine conditions |
| `ORDER BY` | sort |
| `WAS` / `CHANGED` | history searches |

---

## Part 16 — Collaboration features

| Feature | How to demonstrate | Notes |
|---|---|---|
| **Comments** | Add a comment to a bug; switch to the *Comments* tab | Use *Internal* comments only where your plan supports them. |
| **@mention** | Type `@` and a teammate’s name | Notifies the person; it does **not** assign the work item. |
| **Watchers** | Click the eye icon (watch) or add a watcher | Gets notifications without owning the work. |
| **Assignee vs Reporter** | Change both on a bug | Assignee = responsible now; Reporter = who raised it. |
| **Attachments** | Drag a screenshot onto a bug | Never attach secrets or real payment data. |
| **Activity / History** | Open the *History* tab | Shows who changed what and when. |
| **Notifications** | Switch to the student account and show the email/bell | Rules come from a **notification scheme** (Part 18). |
| **Time tracking** | *Log work* on a sub-task; set *Original estimate* | Hours are separate from story points. |
| **Due dates and Calendar** | Set a due date and open the Calendar view | Useful for deadlines, not for Sprint planning. |
| **Votes / Reactions** | Show if enabled | Optional. |
| **Share / Copy link** | **Share** a work item | Permissions still apply. |
| **Keyboard shortcuts** | Press `?` to open the list (for example `c` create, `/` search) | Good speed-up for experienced users. |
| **Clone / Move / Bulk change** | **⋯ → Clone**, **Move**, or bulk change from search | Move can change project or work type. |
| **Archive / Delete** | Show where they live; explain the difference | Prefer closing/archiving to deleting. |

---

## Part 17 — Automation

**Project settings → Automation → Create rule.** A rule is **Trigger → Condition(s) → Action(s)**. Check your plan’s monthly automation run limit before class.

| # | Rule name | Trigger | Condition | Action | Teaching point |
|--:|---|---|---|---|---|
| 1 | Auto-close the parent | A **Sub-task** is transitioned to *Done* | *All sibling sub-tasks* are Done | Transition the **parent** to *Done* (or add a comment asking the tester to verify) | Reduce manual status updates; do not skip acceptance checks |
| 2 | Triage new serious bugs | **Work item created** | Type = Bug **and** Priority in (High, Highest) | Add label `triage`; send an email/Slack message to the Scrum Master | Fast reaction to critical defects |
| 3 | Return fixed bugs to the reporter | Bug is transitioned to *Ready for Retest* | — | **Assign** the bug to the **Reporter** and add a comment “Ready for retest” | Hand-offs without chasing people |
| 4 | Weekly digest | **Scheduled** every Monday 09:00 | JQL: `project = SHOP AND issuetype = Bug AND statusCategory != Done` | Send an email summary | Combines JQL and automation |

Run rule #3 live: move `SHOP-26` to *Ready for Retest* and show the assignee change and the **audit log** entry.

> Component names, trigger names and condition wording differ slightly by Jira version; use the rule builder’s search box to find the nearest equivalent.

---

## Part 18 — Administration overview (demo only)

You do not need students to change these; show them to explain **why Jira is configurable**.

| Area | Where | What it controls | ShopSmart example |
|---|---|---|---|
| **Permissions / roles** | Project settings → Access / Permissions | Who can create, edit, transition, administer | Students = *Member*; instructor = *Administrator* |
| **Issue (work) types** | Project settings → Issue types | Types available and their hierarchy | Add a custom type “Spike” |
| **Workflows** | Part 12 | Statuses and transitions | Bug workflow with *Ready for Retest* |
| **Screens / fields** | Project settings → Fields; Jira settings → Work items | Which fields show when creating/editing | Add *Severity* field to Bug |
| **Custom fields** | Jira settings → Work items → Fields | Extra data | *Severity* (Critical/Major/Minor) |
| **Notification scheme** | Project settings → Notifications | Who gets what email | Notify reporter when a bug is resolved |
| **Priorities / resolutions** | Jira settings → Work items | Allowed values | Add *Cannot Reproduce* |
| **Board configuration** | Board → Board settings | Columns, swimlanes, estimation, quick filters, card colours | Colour cards by type |
| **Integrations** | Apps / Project settings → Integrations | Confluence, GitHub, Bitbucket, Slack | Link commits to `SHOP-12` |

**Development panel demo (optional):** connect a GitHub/Bitbucket repository, create a branch named `SHOP-12-add-to-cart`, and show that Jira links the branch/commits/pull request to the work item automatically (the key in the branch name is what links them).

**Confluence demo (optional):** create a Confluence page `Sprint 1 Retrospective`, link it to the Sprint’s Epic, and show the link on the work item.

---

## Part 19 — Student assignment, rubric and viva

### 19.1 Assignment checklist (extends the Workbook)

**Part A — Structure**
- [ ] Create project `SHOP` and the five Epics.
- [ ] Create ≥ 2 stories per Epic with ≥ 3 acceptance criteria each and story points.
- [ ] Create ≥ 1 Task under an Epic and link it to a Story.
- [ ] Create ≥ 4 Sub-tasks under one Story.
- [ ] Add Components and Labels.

**Part B — Sprint**
- [ ] Create `Sprint 1`, set a goal, plan ≥ 10 points, start it.
- [ ] Move cards across the board and set a WIP limit.
- [ ] Complete the Sprint and show the Sprint report.
- [ ] Write a retrospective with one improvement action.

**Part C — Defects**
- [ ] Report a Bug with steps, expected/actual, environment, component, label, assignee.
- [ ] Demonstrate scenarios A, B and C with transitions and comments.
- [ ] Link a bug to its story; mark one bug as duplicate.

**Part D — Insight**
- [ ] Execute ≥ 5 JQL queries from different categories.
- [ ] Save a filter and add it to a dashboard.
- [ ] Create one automation rule.
- [ ] Create a version and release it.

**Evidence to submit:** project key; screenshots of the Epic hierarchy, Backlog with Sprint, Board, Burndown/Sprint report, Bug with all fields, a saved filter, and the dashboard.

### 19.2 Marking rubric (100 marks)

| Criterion | Excellent (full marks) | Weight |
|---|---|--:|
| Hierarchy and structure | Correct Epic → Story/Task/Bug → Sub-task; clear parent links | 15 |
| User stories and acceptance criteria | Proper format; testable criteria; sensible points | 15 |
| Sprint planning and board use | Realistic goal and commitment; board used correctly | 15 |
| Defect management | Complete reports; correct handling of valid/invalid/disputed bugs | 20 |
| Search and reporting | Correct JQL; saved filter; dashboard/report interpreted | 15 |
| Configuration and automation | Components/labels/versions used; one working rule | 10 |
| Professional communication | Clear comments, consistent naming, no sensitive data | 10 |

### 19.3 Viva questions (selected; the Workbook has 20 more)

1. Why can’t a Task sit under a Story in standard Jira? What do you do instead?
2. Is a Sprint a parent of an Epic? Explain.
3. What is the difference between a Component and a Label?
4. What is the difference between a status and a resolution?
5. Why does a burndown stay flat when work is “in progress”?
6. How do velocity and capacity help plan the next Sprint?
7. A developer rejects your valid bug. What do you do?
8. What does `statusCategory != Done` select, and why use it rather than listing statuses?
9. Name two ways to find all unassigned work in the current Sprint.
10. What is the benefit of linking a Task to a Story with *blocks*?

---

## Appendices

### Appendix A — Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No **Components** menu | Team-managed project | Use Labels, or ask the admin for a company-managed project |
| Cannot find **Epic** type when creating | Hierarchy or type scheme changed | Check **Project settings → Issue types** |
| Task will not accept a Story as parent | Standard hierarchy | Link them (Part 8); use Sub-tasks for Story work |
| **Start sprint** button disabled | Another Sprint is active, or the Sprint is empty | Complete the active Sprint or add items |
| Story points field missing | Not on the screen / not enabled for the board | Board settings → Estimation; add the field to the create screen |
| Import maps Epics wrongly | Parent mapping differs by project type | Import flat, then use Bulk change to set Parents |
| JQL says “field does not exist” | Field name/ID differs | Click the field in the query builder to see its name |
| Cannot edit workflow | Not an administrator | Ask your Jira admin or demo in a sandbox site |
| Automation not firing | Rule disabled, or monthly run limit reached | Check rule status and the audit log |
| Charts are empty | Sprint just started / no items reached Done | Complete a few items, or use the sample charts |

### Appendix B — Glossary

| Term | Definition |
|---|---|
| **Agile** | Incremental, feedback-driven approach to building software. |
| **Scrum** | Agile framework that works in Sprints toward a Product Goal. |
| **Project** | The container of work items, boards and settings. |
| **Epic** | Large goal that spans several Sprints. |
| **Story** | A need written from the user’s perspective. |
| **Task** | A specific piece of (often technical) work. |
| **Sub-task** | A small piece of a parent Story, Task or Bug. |
| **Bug** | A report of behaviour that does not meet its expected result. |
| **Issue / Work item / Ticket** | A tracked record in Jira (“ticket” is informal). |
| **Sprint** | A fixed time-box of one month or less. |
| **Product Backlog** | Ordered list of everything that might be built. |
| **Sprint Backlog** | Sprint Goal + selected items + plan. |
| **Increment** | A usable, tested step toward the Product Goal. |
| **Definition of Done** | Shared quality standard for finished work. |
| **Story points** | Relative size estimate; not hours. |
| **Velocity** | Average points completed per Sprint. |
| **Component** | Managed project area (for example Shopping Cart). |
| **Label** | Free-form keyword. |
| **Version / Release** | A set of work shipping together. |
| **Workflow** | Statuses and the transitions between them. |
| **Resolution** | Why a work item was finished (Done, Duplicate, Won’t Do…). |
| **JQL** | Jira Query Language for advanced search. |
| **Filter** | A saved search. |
| **Dashboard** | A page of gadgets showing filters and charts. |
| **WIP limit** | Maximum cards allowed in a column. |
| **Impediment (flag)** | Something blocking progress. |

### Appendix C — Which Jira tool answers which question?

| Question | Use |
|---|---|
| What are we building and why? | Epics, Stories (Part 5–6) |
| What should we do next? | Backlog ranking (Part 9) |
| What are we doing this Sprint? | Board (Part 10) |
| Are we on track? | Burndown / Sprint report (Part 14) |
| How fast are we? | Velocity (Part 14) |
| When will it ship? | Timeline, Releases (Part 13) |
| What is broken? | Bugs, JQL, dashboards (Parts 11, 15) |
| What is blocked? | Flags, links, `issueLinkType` JQL (Parts 8, 15) |
| How do we reduce manual work? | Automation (Part 17) |

### Appendix D — Official resources

- Jira Cloud documentation and tutorials: <https://support.atlassian.com/jira-software-cloud/>
- JQL reference: <https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/>
- Team-managed vs company-managed projects: <https://support.atlassian.com/jira-software-cloud/docs/what-are-team-managed-and-company-managed-projects/>
- The Scrum Guide: <https://scrumguides.org/scrum-guide.html>

---

*End of guide. Everything in this kit uses fictional data for teaching. Jira Cloud changes frequently — always do a dry run before class.*
