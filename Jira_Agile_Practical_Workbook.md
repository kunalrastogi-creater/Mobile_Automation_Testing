# Jira Practical Workbook: Agile Project Planning and Defect Management

**Course/Lab:** Agile Software Development / Software Testing  
**Tool:** Jira Cloud  
**Project used throughout:** ShopSmart — E-commerce Platform  
**Audience:** Students learning Agile, Scrum, Jira work items, and defect tracking  
**Suggested duration:** 2–3 lab sessions (approximately 2–3 hours total)

---

## 1. Practical objectives

By completing this workbook, students will be able to:

1. Explain Agile and Scrum using a practical project.
2. Create a Jira project and understand its work-item hierarchy.
3. Distinguish projects, epics, sprints, user stories, tasks, subtasks, bugs, issues, and tickets.
4. Write user stories and acceptance criteria.
5. Estimate user stories with story points.
6. Plan and run a Sprint using Scrum events.
7. Report and update defects, including environment details, assignee, components, labels, and comments.
8. Demonstrate valid, invalid, and initially rejected defect scenarios.
9. Search for work items using Basic Search and JQL.
10. Save and reuse a Jira filter.

> **Jira interface note:** Jira Cloud menus and work-item terminology vary by project template, plan, permissions, and product updates. In some interfaces, “issue” is being replaced by “work item.” If a field or menu described below is unavailable, use the equivalent option available in your site or ask your Jira administrator.

---

## 2. Project scenario

You are part of a software team building **ShopSmart**, an e-commerce platform where customers can:

- Register and sign in.
- Browse and search products.
- Add products to a shopping cart.
- Apply discount coupons.
- Pay online.
- Track orders and manage their account.

The team will use Agile and Scrum to deliver features incrementally. Jira will be used to organize work, plan Sprints, assign responsibilities, report defects, and search for issues.

### Suggested team roles

| Role | Responsibility |
|---|---|
| Product Owner | Prioritizes the Product Backlog and clarifies product value |
| Scrum Master | Helps the team use Scrum effectively and address impediments |
| Developer | Implements and fixes features |
| Tester / QA | Tests features and reports defects |
| Team member | May perform development, testing, design, documentation, or other delivery work |

In Scrum, “Developers” means the people in the Scrum Team who create the usable product increment; it is not limited to programmers.

---

## 3. Agile and Scrum concepts

### 3.1 Agile

Agile is an approach to developing software incrementally, using feedback and adapting to changing requirements.

**ShopSmart example:** Deliver product browsing first, then the cart, then payment, rather than waiting until every feature is complete.

### 3.2 Scrum

Scrum is an Agile framework in which a team works toward a Product Goal through Sprints and inspects and adapts its work regularly.

### 3.3 Sprint

A Sprint is a fixed-length period of one month or less. Two weeks is a common choice.

**ShopSmart example:** Sprint 1 focuses on product browsing. Sprint 2 focuses on cart functionality.

A Sprint is a time-boxed cycle, not a parent work item and not an Epic.

### 3.4 Epic

An Epic is a large feature or goal that can be broken into smaller work items and may span multiple Sprints.

### 3.5 User story

A user story describes a need from the user's perspective.

**Common format:**

> As a [type of user], I want [feature], so that [benefit].

### 3.6 Task

A specific piece of work required to deliver a feature. Tasks may be technical or non-technical.

### 3.7 Sub-task

A smaller work item created under a supported parent item, such as a task or story. It should represent a manageable piece of its parent's work.

### 3.8 Bug / defect

A report of behavior that does not meet an expected requirement or result. In Jira, a Bug is typically a work-item type.

### 3.9 Issue and ticket

An **issue** is a tracked work item in Jira. A **ticket** is a common informal term for a tracked record. The same Jira Bug, Story, or Task can be called a ticket; a ticket is not necessarily a separate work-item type.

### 3.10 Acceptance criteria

Conditions that must be satisfied for a story to be accepted.

### 3.11 Story points

A relative estimate of effort, complexity, and uncertainty. Story points are not hours or days.

### 3.12 Product Backlog and Sprint Backlog

- **Product Backlog:** Ordered list of work that may improve the product.
- **Sprint Backlog:** The Sprint Goal, selected Product Backlog items, and the plan for delivering them.

---

## 4. Complete ShopSmart project plan and hierarchy

Use the following as the planned structure. Jira configurations differ: some projects support Epic as a parent of Stories, Tasks, and Bugs; tasks may contain subtasks; and a Sprint contains selected work items. A Sprint is **not** the parent of an Epic. A Bug does not have to be a child of a story.

### Project

**Project title:** ShopSmart — E-commerce Platform  
**Suggested project key:** `SHOP`  
**Project template:** Scrum  
**Project goal:** Build a reliable online shopping platform where customers can discover products, place orders, and track purchases.

### Epics in the project

| Epic ID (illustrative) | Epic title | Goal |
|---|---|---|
| SHOP-E1 | User Account Management | Customers can register, sign in, and manage their profiles |
| SHOP-E2 | Product Catalog and Search | Customers can browse, search, and filter products |
| SHOP-E3 | Shopping Cart Management | Customers can add, update, and remove cart items |
| SHOP-E4 | Checkout and Payment | Customers can place orders and pay securely |
| SHOP-E5 | Order Tracking and History | Customers can view order status and past orders |

> The IDs above are teaching labels, not real Jira-generated keys. Jira creates actual keys based on your project configuration.

### Sprint plan

| Sprint | Duration | Sprint Goal | Example work |
|---|---|---|---|
| Sprint 1 | 2 weeks | Customers can discover products | Product listing, product details, search |
| Sprint 2 | 2 weeks | Customers can manage a shopping cart | Add, update, remove items; cart totals |
| Sprint 3 | 2 weeks | Customers can complete checkout | Address, coupon validation, payment |
| Sprint 4 | 2 weeks | Customers can access their orders | Order history, status, profile improvements |

These are example allocations. Work should be selected according to priority, dependencies, team capacity, and the Sprint Goal. Epics can span multiple Sprints.

### Work-item breakdown

#### Epic E1: User Account Management

**Story E1-S1 — Customer registration**

As a customer, I want to create an account so that I can shop using my personal profile.

Acceptance criteria:
- Required fields are validated.
- A valid registration creates an account.
- Duplicate email addresses are handled clearly.
- Passwords are handled securely.

Possible tasks:
- Build registration form.
  - Sub-task: Add name and email fields.
  - Sub-task: Add password field and validation messages.
- Implement registration API.
  - Sub-task: Validate input on the server.
  - Sub-task: Store password using an approved password-hashing approach.
- Test registration scenarios.

**Story E1-S2 — Customer sign-in**

As a registered customer, I want to sign in so that I can access my account.

Acceptance criteria:
- Valid credentials allow sign-in.
- Invalid credentials show a safe error message.
- The session or token is handled securely.

Possible tasks:
- Build sign-in interface.
- Implement authentication API.
- Test valid and invalid credentials.

#### Epic E2: Product Catalog and Search

**Story E2-S1 — Browse products**

As a customer, I want to browse products so that I can discover items to buy.

Acceptance criteria:
- Product cards show name and price.
- Selecting a product opens its details.
- Unavailable products are clearly identified.

Possible tasks:
- Create product listing UI.
- Create product details page.
- Connect product API.

**Story E2-S2 — Search products**

As a customer, I want to search by product name so that I can find an item quickly.

Acceptance criteria:
- Matching products are displayed.
- No-match searches show a helpful message.
- Search input is handled safely.

Possible tasks:
- Build search input.
  - Sub-task: Add search field.
  - Sub-task: Display search results.
- Implement search API.
- Test matching and no-match queries.

#### Epic E3: Shopping Cart Management

**Story E3-S1 — Add products to cart**

As a customer, I want to add a product to my cart so that I can purchase it later.

Acceptance criteria:
- An available product can be added.
- The selected quantity is displayed correctly.
- The cart total reflects the quantity.
- Unavailable products cannot be added.

Possible tasks:
- Build Add to Cart control.
  - Sub-task: Add button and loading state.
  - Sub-task: Display success/error feedback.
- Implement cart API.
  - Sub-task: Validate product availability.
  - Sub-task: Calculate quantity and subtotal.
- Persist cart data.
- Test cart behavior.

**Story E3-S2 — Update and remove cart items**

As a customer, I want to change quantities or remove items so that my cart reflects what I intend to buy.

Acceptance criteria:
- Quantity can be updated within allowed limits.
- Removing an item updates the cart.
- Totals are recalculated correctly.

Possible tasks:
- Implement quantity controls.
- Implement remove-item API.
- Test totals and boundary cases.

#### Epic E4: Checkout and Payment

**Story E4-S1 — Apply a discount coupon**

As a customer, I want to apply a valid coupon so that I can receive an eligible discount.

Acceptance criteria:
- A valid coupon applies the correct discount.
- Expired or invalid coupons are rejected with an explanation.
- Minimum order conditions are enforced.

Possible tasks:
- Build coupon input.
- Implement coupon validation.
- Test valid, invalid, expired, and minimum-order scenarios.

**Story E4-S2 — Pay for an order**

As a customer, I want to pay online so that I can complete my purchase.

Acceptance criteria:
- The customer sees the final payable amount.
- Payment success creates or confirms the order appropriately.
- Payment failure is handled without falsely showing success.
- Sensitive payment data is handled using the approved payment provider.

Possible tasks:
- Integrate payment provider in the approved test environment.
- Handle success and failure responses.
- Test payment scenarios.

#### Epic E5: Order Tracking and History

**Story E5-S1 — View order history**

As a customer, I want to see my previous orders so that I can review my purchases.

Acceptance criteria:
- Only the signed-in customer's orders are shown.
- Each order shows its ID, date, total, and status.
- Empty history is handled clearly.

Possible tasks:
- Build order history page.
- Implement order history API.
- Test access control and order display.

**Story E5-S2 — Track an order**

As a customer, I want to view my order status so that I know its progress.

Acceptance criteria:
- The current status is displayed.
- Status changes are reflected according to the system's update rules.
- Customers cannot view another customer's order.

Possible tasks:
- Build order status view.
- Implement status retrieval.
- Test authorization and status display.

---

## 5. Step-by-step: Create the Jira project

### Step 1 — Create a Jira account/site

1. Open [Atlassian Jira](https://www.atlassian.com/software/jira).
2. Sign in or create an Atlassian account.
3. Create a Jira site if prompted.
4. Choose the available free plan or trial according to current eligibility.
5. Complete the setup.

### Step 2 — Create the project

1. Open Jira.
2. Choose **Projects** or the project-creation option.
3. Select a **Scrum** template if available.
4. Enter the project name: `ShopSmart — E-commerce Platform`.
5. Use `SHOP` as the suggested key if Jira permits it.
6. Choose the access settings appropriate for the class.
7. Create the project.

**Verify:** Open the project and locate its board, backlog, work items, and settings.

### Step 3 — Explore the backlog and board

1. Open the project backlog.
2. Identify the Sprint area and Product Backlog.
3. Locate the control for creating a work item.
4. Open the board and examine columns such as To Do, In Progress, and Done.
5. Explain that board columns represent workflow states; they do not automatically mean a work item is complete unless the workflow and completion criteria support that interpretation.

---

## 6. Step-by-step: Create Epics and user stories

### Step 4 — Create Epics

Create these five Epics, if Epic creation is available:

1. User Account Management
2. Product Catalog and Search
3. Shopping Cart Management
4. Checkout and Payment
5. Order Tracking and History

For each Epic:

1. Select **Create** or the relevant work-item creation control.
2. Choose **Epic** as the type.
3. Enter the Epic name/title and description.
4. Set priority or other required fields if appropriate.
5. Save it.
6. Repeat for the other Epics.

**Verify:** Open each Epic and check its details. Use Jira's Epic/parent field or the project's hierarchy view to associate child work items where supported.

### Step 5 — Create user stories

Create at least these stories:

- Customer registration
- Browse products
- Search products
- Add products to cart
- Update and remove cart items
- Apply a discount coupon
- Pay for an order
- View order history
- Track an order

For each story:

1. Create a Story work item.
2. Write the summary in clear, user-focused language.
3. Add the user story statement in the description.
4. Add acceptance criteria.
5. Set priority.
6. Associate the story with the correct Epic using the Epic/parent field supported by your Jira project.
7. Save.

**Verify:** Open the Epic and confirm the story appears under it or is linked as expected.

### Step 6 — Create tasks

Under the relevant story or as linked work items according to the Jira hierarchy, create tasks such as:

- Build the cart UI.
- Implement the cart API.
- Persist cart data.
- Test cart quantity and totals.

1. Create a Task.
2. Write a clear action-oriented summary.
3. Add a description and completion criteria.
4. Assign an owner if known.
5. Link it to the relevant story or parent item using the supported field or link type.
6. Save.

> Jira's exact parent-child rules differ across versions and project configurations. If a Task cannot be a child of a Story in your project, link the Task to the Story or use the supported hierarchy. Do not assume every project supports every parent-child combination.

### Step 7 — Create subtasks

1. Open a parent Task that supports subtasks.
2. Select **Add subtask** or the equivalent action.
3. Create small pieces of work, such as:
   - Add the quantity control.
   - Validate the quantity.
   - Display the updated subtotal.
4. Assign the subtasks if appropriate.
5. Save and confirm that they appear under the parent.

**Verify:** Open the parent Task and inspect its subtasks.

---

## 7. Step-by-step: Plan a Sprint

### Step 8 — Refine the Product Backlog

Before Sprint Planning:

1. Review the highest-priority backlog items.
2. Clarify unclear requirements.
3. Split stories that are too large.
4. Add acceptance criteria.
5. Discuss dependencies and risks.
6. Estimate the stories.
7. Reorder the backlog according to priority.

Backlog refinement is ongoing work, not a formal Scrum event with a mandatory fixed duration.

### Step 9 — Estimate Story Points

A team may use a Fibonacci-style scale such as **1, 2, 3, 5, 8, 13, 21**.

| Example story | Illustrative points | Reason |
|---|---:|---|
| Display product details | 2 | Straightforward |
| Add product to cart | 3 | UI and cart logic |
| Apply coupon | 5 | Pricing rules and validation |
| Integrate payment | 8 | External integration and failure handling |
| Personalized recommendations | 13 | Greater complexity and uncertainty |

These values are examples, not prescribed estimates. The team should agree on estimates after discussing complexity, effort, uncertainty, and dependencies.

**Planning Poker activity:**

1. Read one story to the team.
2. Each member selects an estimate independently.
3. Reveal estimates together.
4. Ask members with the highest and lowest estimates to explain their assumptions.
5. Discuss missing requirements and risks.
6. Estimate again and record the team's agreed estimate.

Story points are relative estimates, not hours. Do not compare story-point values across different teams as if they were standardized units.

### Step 10 — Create Sprint 1

Suggested Sprint Goal:

> Customers can discover products by browsing product listings and viewing product details.

1. Open the backlog.
2. Create a Sprint if one does not exist.
3. Name it `Sprint 1 — Product Discovery`.
4. Set the Sprint duration/dates if your Jira interface requests them.
5. Move suitable stories into the Sprint, such as Browse Products and Search Products.
6. Check dependencies, priorities, and team capacity.
7. Conduct Sprint Planning.
8. Agree on the Sprint Goal.
9. Start the Sprint using the available action.

A Sprint is a time-boxed cycle. It is not an Epic, and a Sprint does not become the parent of its stories.

### Step 11 — Conduct the Sprint events

**Sprint Planning**
- Why is this Sprint valuable?
- What can be completed?
- How will the selected work be delivered?

**Daily Scrum**
- Developers inspect progress toward the Sprint Goal.
- They adapt their plan and surface impediments.
- The event is time-boxed to 15 minutes.

**Sprint Review**
- Demonstrate the working product increment.
- Gather stakeholder feedback.
- Discuss progress toward the Product Goal.
- Adapt the Product Backlog as appropriate.

**Sprint Retrospective**
- Discuss what went well.
- Identify problems and their causes.
- Agree on practical improvements for the next Sprint.

**Backlog Refinement**
- Clarify and estimate upcoming items throughout the Sprint as needed.

### Step 12 — Repeat for later Sprints

Suggested goals:

- **Sprint 2:** Customers can add, update, and remove cart items.
- **Sprint 3:** Customers can complete checkout and use the payment test environment.
- **Sprint 4:** Customers can view order history and track orders.

These are sample plans. The team should select work based on priority, dependencies, capacity, and the Sprint Goal.

---

## 8. Step-by-step: Report a new defect

### Defect example

**Summary:** Cart displays an incorrect product quantity

**Precondition:** The product is available and the customer can access the cart.

**Steps to reproduce:**
1. Open the ShopSmart application.
2. Select an available product.
3. Add two units to the cart.
4. Open the cart page.

**Expected result:** The cart displays quantity 2.

**Actual result:** The cart displays quantity 1.

### Step 13 — Create the Bug

1. Open the ShopSmart project.
2. Select **Create**.
3. Choose **Bug** as the work-item type, if available.
4. Enter the summary.
5. Enter the precondition, steps to reproduce, expected result, and actual result.
6. Set priority according to team policy.
7. Add any relevant evidence.
8. Create the Bug.
9. Record the real Jira-generated issue key.

The sample key `SHOP-101` is illustrative only; use the key Jira generates.

### Step 14 — Search for and update the defect

1. Open the Bug by its key or use Jira search.
2. Select **Edit** or update the fields directly.
3. Change priority if required.
4. Assign it to the appropriate developer.
5. Update the description if more evidence is available.
6. Save the changes.
7. Verify the updated values.

### Step 15 — Add environment information

Include details relevant to reproducing the defect:

| Field | Sample value |
|---|---|
| Operating system | Windows 11 |
| Browser | Google Chrome |
| Application | ShopSmart staging |
| Build | 1.2.0 |
| Device | Desktop computer |

1. Open or create the Bug.
2. Locate the Environment field, if available.
3. Enter the operating system, browser, device, application version, and build as relevant.
4. Save the Bug.

If Environment is unavailable, ask the Jira administrator to configure the field or use the project's agreed description format.

### Step 16 — Assign and involve team members

1. Set the Reporter to the person reporting the defect, where editable.
2. Set the Assignee to the person responsible for investigation/fixing.
3. Add a comment describing the issue or requesting investigation.
4. Mention a teammate using `@` if supported.
5. Add watchers or participants if those options are available.
6. Save and confirm the assignment.

**Example:**
- Reporter: QA Tester
- Assignee: Backend Developer
- Comment: “Please investigate the cart quantity calculation and verify the quantity returned by the cart API.”

Assignment, comments, mentions, and watchers serve different purposes. A mention does not necessarily assign a Bug.

### Step 17 — Define a Component

Components represent functional areas of a project, if supported by its configuration.

1. Open **Project settings**.
2. Locate **Components**, if available.
3. Create `Shopping Cart`.
4. Optionally define a component lead or default assignee.
5. Open the cart Bug.
6. Set Component to `Shopping Cart`.
7. Save.

Other possible components:
- User Account
- Product Catalog
- Checkout
- Payment
- Order Tracking

If Components is unavailable, check the project type and permissions or ask the administrator.

### Step 18 — Add labels

Labels are flexible keywords used to categorize and search work items.

1. Open the Bug.
2. Locate the Labels field.
3. Add labels such as `regression`, `cart`, or `release-1-2`.
4. Save the Bug.
5. Search for the label later using Basic Search or JQL.

Use consistent spelling and naming conventions across the team.

### Step 19 — Add evidence and comments

Where appropriate, attach:
- Screenshot of the incorrect quantity.
- Short screen recording.
- Relevant error logs.
- Browser/device details.
- Build or version information.

Avoid attaching credentials, payment card data, or unnecessary personal information.

---

## 9. Bug life cycle exercises

The precise status names and transitions depend on the Jira workflow. The following are teaching examples, not mandatory Jira statuses.

### Exercise A — Valid defect

A customer adds two units to the cart, but the cart shows one. The requirement says the cart must show the selected quantity.

Example flow:

`Open → Assigned → In Progress → Fixed/Resolved → Retest → Closed`

1. Tester creates the Bug with clear reproduction steps.
2. The Bug is assigned to a developer.
3. The developer reproduces and fixes it.
4. The developer marks it ready for verification.
5. The tester retests the scenario.
6. If the expected behavior is achieved, the tester closes the Bug according to the workflow.
7. If the problem remains, the tester reopens or returns it for more work.

### Exercise B — Invalid defect

A tester reports that a coupon does not apply to every product. The approved requirement says the coupon applies only to selected products.

Example flow:

`Open → Investigation → Rejected / Not a Bug → Closed`

1. Tester reports the behavior.
2. Developer checks the approved requirement and reproduces the result.
3. The team determines that the application is behaving as specified.
4. The developer records the reason and supporting evidence.
5. The issue is resolved using the appropriate configured resolution.

Use “Not a Bug” only when the behavior is genuinely correct. “Cannot Reproduce,” “Won't Fix,” and “Duplicate” describe different situations.

### Exercise C — Valid defect initially rejected by a developer

The cart clears after refreshing the page. The developer initially believes this is expected, but the approved requirement says the cart must persist.

Example flow:

`Open → Assigned → Rejected/Disputed → Reopened or Reassigned → In Progress → Retest → Closed`

1. Tester reports the issue with steps and evidence.
2. Developer initially rejects it and explains the reason.
3. Tester provides the approved requirement and reproducible evidence.
4. The team discusses the disagreement based on facts.
5. If confirmed as a genuine defect, the issue is returned to active work.
6. Developer fixes it.
7. Tester retests and closes it only when the acceptance conditions are satisfied.

A developer's rejection is not proof that a defect is invalid. Resolve disagreements using requirements, expected behavior, and reproducible evidence.

---

## 10. Basic Search in Jira

### Step 20 — Search using fields

1. Open the project's issue/work-item search page, often under **Filters**.
2. Choose **Basic** search if available.
3. Select Project = ShopSmart.
4. Select Type = Bug.
5. Add Status, Assignee, Priority, or other available fields.
6. Run the search.
7. Open a result and verify its details.

**Practice request:** Find all high-priority bugs that are not complete.

The precise labels and available fields depend on your Jira interface and project configuration.

---

## 11. Advanced Search with JQL

JQL stands for **Jira Query Language**. It allows users to search for work items by combining conditions.

### Step 21 — Open Advanced Search

1. Open the Jira search page.
2. Switch to **JQL** or **Advanced** mode.
3. Enter a query.
4. Run the query.
5. Review the results.
6. Save the search as a filter if the option is available.

Replace `SHOP` with the actual project key. Use actual field values from your project.

### Query 1 — Find all Bugs

```sql
project = SHOP AND issuetype = Bug
```

### Query 2 — Find unresolved high-priority Bugs

```sql
project = SHOP
AND issuetype = Bug
AND priority = High
AND statusCategory != Done
```

### Query 3 — Find Bugs assigned to the current user

```sql
project = SHOP
AND issuetype = Bug
AND assignee = currentUser()
```

### Query 4 — Find issues tagged for regression testing

```sql
project = SHOP AND labels = regression
```

### Query 5 — Find unassigned work items

```sql
project = SHOP AND assignee IS EMPTY
```

### Query 6 — Find recently updated Bugs

```sql
project = SHOP
AND issuetype = Bug
ORDER BY updated DESC
```

### Query 7 — Find issues created in October 2026

```sql
project = SHOP
AND created >= "2026-10-01"
AND created < "2026-11-01"
```

### Query 8 — Search by summary text

```sql
project = SHOP AND summary ~ "cart"
```

### Query 9 — Search by component

```sql
project = SHOP AND component = "Shopping Cart"
```

This requires Components to be configured and the field/value to be supported in the project.

### Query 10 — Combine several conditions

```sql
project = SHOP
AND issuetype = Bug
AND priority IN (High, Highest)
AND statusCategory != Done
ORDER BY priority DESC, created ASC
```

JQL field names and accepted values can vary by Jira product and configuration. If a query returns an error, check the field name, project key, issue type, and available values.

### Common JQL operators

| Operator | Meaning |
|---|---|
| `=` | Equals |
| `!=` | Does not equal |
| `AND` | Both conditions must match |
| `OR` | Either condition can match |
| `IN (...)` | Matches one of the listed values |
| `IS EMPTY` | Field has no value |
| `~` | Text search for supported fields |
| `ORDER BY` | Sorts results |

### Step 22 — Save and reuse a filter

1. Run a useful query, such as all unfinished high-priority Bugs.
2. Select **Save as** or the equivalent filter-saving option.
3. Name the filter `ShopSmart — Open High-Priority Bugs`.
4. Save it.
5. Reopen it from **Filters**.
6. Update the query or filter criteria when needed.
7. Share it only if permitted and appropriate.

Official guide: [Use advanced search with Jira Query Language (JQL)](https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/).

---

## 12. Scrum events: class discussion

| Event / activity | Main purpose | ShopSmart example |
|---|---|---|
| Sprint Planning | Set the Sprint Goal and plan work | Select product search stories |
| Daily Scrum | Inspect progress and adapt the plan | Discuss a blocked search API |
| Sprint Review | Inspect the product and gather feedback | Demonstrate product search to stakeholders |
| Sprint Retrospective | Improve team effectiveness | Agree to test APIs earlier |
| Backlog Refinement | Clarify, split, and estimate upcoming items | Define partial-match search requirements |

**Remember:** Backlog Refinement is ongoing work, not a formal Scrum event. Sprint Planning, Daily Scrum, Sprint Review, and Sprint Retrospective are formal Scrum events.

---

## 13. Student practical assignment

**Task:** In your ShopSmart Jira project, complete the following.

### Part A — Project structure

- [ ] Create the project.
- [ ] Create at least three Epics.
- [ ] Create at least two user stories under each Epic, using the supported parent/Epic association.
- [ ] Add at least three acceptance criteria to each story.
- [ ] Create tasks for one story.
- [ ] Create subtasks under a supported parent task.
- [ ] Estimate stories using story points if your project supports the field.

### Part B — Sprint planning

- [ ] Create Sprint 1.
- [ ] Define a Sprint Goal.
- [ ] Select appropriate backlog items.
- [ ] Start the Sprint if permitted.
- [ ] Explain what happens during each Scrum event.

### Part C — Defect management

- [ ] Create a Bug with reproducible steps.
- [ ] Include expected and actual results.
- [ ] Add environment details.
- [ ] Assign it to a team member.
- [ ] Add a Component if supported.
- [ ] Add a Label.
- [ ] Add a comment or mention a teammate.
- [ ] Demonstrate valid, invalid, and initially rejected defect scenarios.

### Part D — Search and filters

- [ ] Find Bugs using Basic Search.
- [ ] Execute at least three JQL queries.
- [ ] Save a filter.
- [ ] Reopen the saved filter and explain its purpose.

**Submission evidence:** Submit the project key, screenshots of the hierarchy and Sprint, two user stories with acceptance criteria, one task/subtask example, one complete Bug report, and screenshots or copied text of three successful searches.

---

## 14. Viva questions

1. What is Agile?
2. What is Scrum?
3. How is a Sprint different from an Epic?
4. What is a user story?
5. What are acceptance criteria?
6. How does a Task differ from a Sub-task?
7. What is a Bug?
8. What is the difference between an issue and a ticket?
9. What are Story Points, and why are they not hours?
10. What is Planning Poker?
11. What is the purpose of Sprint Planning?
12. How does Sprint Review differ from Sprint Retrospective?
13. What is Backlog Refinement?
14. What is the difference between a Component and a Label?
15. What information should a defect report contain?
16. How do expected and actual results differ?
17. Can a valid defect initially be rejected?
18. What is JQL?
19. What is the purpose of saving a Jira filter?
20. Is a Sprint a parent work item of an Epic?

---

## 15. Quick revision sheet

- **Agile:** Incremental, feedback-driven approach to software development.
- **Scrum:** Agile framework using Sprints.
- **Project:** The overall product/workspace being managed.
- **Epic:** Large feature or business goal.
- **Sprint:** Fixed time-boxed cycle of one month or less.
- **User Story:** A user-centered requirement.
- **Acceptance criteria:** Conditions for accepting the story.
- **Task:** A specific piece of work.
- **Sub-task:** A smaller work item under a supported parent.
- **Bug/Defect:** A report of unexpected behavior.
- **Issue:** A tracked work item in Jira.
- **Ticket:** Common term for a tracked record.
- **Story Points:** Relative estimate of work, complexity, and uncertainty.
- **Product Backlog:** Ordered work for the product.
- **Sprint Backlog:** Sprint Goal, selected work items, and delivery plan.
- **Sprint Planning:** Plan the Sprint.
- **Daily Scrum:** Inspect progress toward the Sprint Goal.
- **Sprint Review:** Inspect the product and gather feedback.
- **Sprint Retrospective:** Improve the team's way of working.
- **Backlog Refinement:** Clarify and estimate future work.
- **Component:** A defined area of a project, where supported.
- **Label:** A flexible keyword for categorization.
- **Basic Search:** Search with selectable fields.
- **JQL:** Advanced Jira search language.
- **Bug life cycle:** The configured workflow used to investigate, fix, verify, and resolve a defect.

### Official resources

- [Jira](https://www.atlassian.com/software/jira)
- [Get started with Jira](https://www.atlassian.com/software/jira/guides/getting-started/overview)
- [Jira JQL documentation](https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/)
- [The Scrum Guide](https://scrumguides.org/scrum-guide.html)
