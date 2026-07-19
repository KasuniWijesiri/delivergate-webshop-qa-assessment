# 📊 Test Summary Report
### **DeliverGate Webshop – QA Practical Exercise Evaluation**

---

## 📋 Document Information
| Property | Details |
| :--- | :--- |
| **Application Under Test** | Delivergate Webshop (Demo Instance) |
| **Environment / URL** | [https://demo-6-webshop.delivergate.com/](https://demo-6-webshop.delivergate.com/) |
| **Testing Type** | Functional (UI), API / Technical, Exploratory, Cross-Browser & Responsive |
| **Test Period** | 15 – 19 July 2026 (5-Day Comprehensive Execution Cycle) |
| **Report Prepared By** | QA Candidate – Associate QA Engineer Practical Exam |
| **Report Date** | 19 July 2026 |
| **Recipients** | zainab@delivergate.com *(cc: rushantha@delivergate.com)* |

---

## 1. Scope & Test Environment

This report summarises the QA effort performed against the Delivergate Webshop demo instance as part of the Associate QA Engineer practical exercise. Testing covered core customer-facing flows across functional, API/technical, exploratory, cross-browser, and responsive dimensions.

### 1.1 Environment Details
* **Application Under Test:** Delivergate Webshop demo instance
* **URL:** [https://demo-6-webshop.delivergate.com/](https://demo-6-webshop.delivergate.com/)
* **Browsers Evaluated:** Google Chrome (Primary Baseline), Microsoft Edge (Cross-Browser Target)
* **Devices / Viewports:** Desktop Layout Engines and Mobile Viewport (Responsive Breakpoint Mode)
* **Test Period:** 15 – 19 July 2026

### 1.2 Feature Areas Covered
* **Authentication Management:** Sign up, login, and logout mechanics—including invalid credentials, duplicate email registration checks, and session expiry controls.
* **Navigation Core:** Outlet selection arrays and location routing workflows.
* **Order Now Search Engine:** Structural search queries including exact matches, partial matches, no-results states, and special character sanitization.
* **Cart Management Framework:** Add/remove actions, interactive quantity step updates, total price recalculation algorithms, and max-quantity boundary constraints.
* **Checkout Pipeline:** Empty cart exception handling configured for both *Collection* and *Delivery* modes.
* **API & Technical Layers:** Underlying network API calls backing user registration, valid/invalid authentication payloads, add-to-cart pipelines, and outlet/promotion data fetch requests.
* **Exploratory Testing Arrays:** Deep-dive ad-hoc testing across checkout grids, table reservation forms, account configurations, and contact pages.
* **Compatibility Inconsistencies:** Cross-browser (Chrome vs Edge rendering) and mobile-responsive spot verifications.

---

## 2. Test Execution Summary

A total of **22 structured test cases** were executed across the functional UI and API/technical execution layers.

| Test Layer | Executed | Passed | Failed | Blocked | Pass Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Functional (UI)** | 17 | 15 | 2 | 0 | **88%** |
| **API / Technical** | 5 | 4 | 1 | 0 | **80%** |
| **🏆 Total** | **22** | **19** | **3** | **0** | **86%** |

> 🔍 **Execution Note:** Two functional test cases and one API test case did not meet expected behavior metrics: session timeout was not enforced after extended inactivity (`TC_006`), no maximum cart-quantity limit could be confirmed (`TC_015`), and the invalid-login API endpoint returned a `500 Internal Server Error` instead of a secure `401 Unauthorized` standard (`API-003`). These are tracked as defects below.

---

## 3. Defect Summary

Exploratory testing across checkout pipelines, table reservations, account panels, and cross-browser/responsive testing loops surfaced **15 defects in total**.

### 3.1 Defect Metrics by Severity
| Severity | Defect Count | % of Total | Visual Representation |
| :--- | :---: | :---: | :--- |
| 🔴 **Critical** | 3 | 20% | █ █ █ (20%) |
| 🟠 **High** | 5 | 33% | █ █ █ █ █ (33%) |
| 🟡 **Medium** | 4 | 27% | █ █ █ █ (27%) |
| 🟢 **Low** | 3 | 20% | █ █ █ (20%) |
| **📊 Total** | **15** | **100%** | **100% Assessed** |

### 3.2 Top 3 Most Impactful Issues (Release Blockers)
| Bug ID | Severity | Issue Description | Real Business & Technical Impact |
| :---: | :---: | :--- | :--- |
| **BUG-013** | 🔴 Critical | Delivery checkout hangs indefinitely on *“Your Order is Placing...”* text overlay after successful payment; no order confirmation or screen redirection occurs. | Customers may be charged multiple times with zero confirmation feedback—presents a direct revenue block and brand trust risk. |
| **BUG-007** | 🔴 Critical | *Snooker Night* table reservation module rejects every future date input with a hardcoded *“Please try a different date.”* warning. | The entire online reservation flow for this specific premium event type is completely broken and unusable. |
| **BUG-015** | 🔴 Critical | The *My Account* portal sub-navigation menu links disappear entirely on compact mobile smartphone viewports. | Mobile users cannot access Orders, Bookings, or Rewards sections from their profile—core portal usability is broken on mobile devices. |

### 3.3 Cross-Browser & Responsive Inconsistency Findings
* **BUG-014 (Low Severity):** Microsoft Edge's Chromium engine automatically injects a native password-reveal eye icon into the password input mask that Google Chrome does not display, causing minor visual styling inconsistencies between browsers.
* **BUG-015 (Critical Severity):** On mobile viewports, the horizontal *My Account* sub-navigation panel bar (`General`, `My Orders`, etc.) collapses and hides completely, leaving smartphone users completely trapped on the baseline *General* configuration tab.

---

## 4. Risk-Based Test Prioritisation

Impact and Likelihood parameters were scored from **1 (Low)** to **5 (High)** per module block. 
*Formula applied: **Risk Score = Impact × Likelihood***

| Feature / Module | Impact (1-5) | Likelihood (1-5) | Risk Score | Test Priority Assignment |
| :--- | :---: | :---: | :---: | :--- |
| 🛒 **Checkout / Payment** | 5 | 5 | **25** | 🔴 High / Critical |
| 🔑 **Sign up / Login** | 5 | 3 | **15** | 🔴 High |
| 🔍 **Order Now / Search** | 4 | 3 | **12** | 🟡 Medium |
| 📦 **Cart (Add/Remove)** | 4 | 3 | **12** | 🟡 Medium |
| 📍 **Outlet Selection** | 4 | 2 | **8** | 🟡 Medium |
| 📜 **Order History** | 2 | 3 | **6** | 🟢 Low |

> 🎯 **Prioritisation Strategy:** Checkout/Payment ranked as the highest-risk module (Score: 25). This was validated by our discovery of `BUG-013` (checkout hanging status post-payment), proving that this module correctly demanded, and must continue to receive, the deepest automated test coverage. Sign up/Login ranks second and will remain a top objective for upcoming regression scripts.

---

## 5. Overall Risk Assessment & Recommendation

### 🛑 Final Release Status: NOT READY TO SHIP

#### **Core Strengths Identified:**
Core browsing paths, menu item catalog searching, and basic cart interactions are structurally stable. This is backed by a clean pass rate where **15 out of 17 functional UI test cases** and **4 out of 5 core API test cases** executed successfully according to standard specifications.

#### **Release Blockers (Critical Exposures):**
Despite core stability, three **Critical defects** remain completely unresolved in operational paths directly driving business revenue and essential usability:
* **BUG-013:** Delivery checkout loop hangs permanently on *“Your Order is Placing...”* after valid card deduction, leaving transactions unconfirmed.
* **BUG-007:** Premium *Snooker Night* reservations reject all calendar data inputs, completely breaking booking lines.
* **BUG-015:** Mobile responsive navigation states drop the account menu block entirely, trapping active user sessions.

#### **Final Recommendation:**
The platform **cannot be deployed to production** in its current configuration. The Checkout/Payment flow—the highest-valued section on our risk matrix—features an active Critical defect that charges users without generating database order configurations. 

**BUG-013, BUG-007, and BUG-015 must be treated as hotfix release blockers.** Once fixed and verified via targeted regression cycles, the remaining High, Medium, and Low defects can be triaged securely for deployment in a follow-up optimization patch (*Ship-with-Caveats* framework).

---

## 6. Engineering Suggestions for Improvement

### 🛠️ 6.1 Product Adjustments
* **Session Integrity Control:** Define and strictly enforce a server-side session-timeout policy; current tokens remain active indefinitely after an hour of zero user activity (`TC_006`).
* **Input Boundary Ingestion:** Enforce an explicit maximum cart-quantity cap constraint on both frontend DOM states and backend controllers (`TC_015`, `BUG-004`) to prevent UI number container truncation when values exceed 1,000.
* **API Error Contract Standardization:** Modernize authentication routing to return industry-standard HTTP validation status codes (e.g., `401 Unauthorized`) for invalid login attempts rather than leaking raw `500 Internal Server Errors` (`API-003`, `BUG-001`).
* **Gateway Callback Resolvers:** Refactor post-payment asynchronous callback hooks in both Delivery and Collection engines to ensure user endpoints are routed smoothly to an explicit success confirmation UI page (`BUG-013`, `BUG-010`).
* **Real-Time Inventory Asserts:** Implement real-time transactional availability re-verification at the immediate point of payment submission for table bookings, aligning payment success statuses with actual database row assignment (`BUG-007`, `BUG-008`, `BUG-009`).
* **Mobile Breakpoint Responsive UI:** Re-architect the *My Account* layout links to dynamically swap from a horizontal layout into a compact, touch-optimized mobile dropdown menu or scrollable list widget (`BUG-015`).

### 🔄 6.2 Process Optimization
* **Automated Transaction Pipelines:** Establish automated end-to-end UI regression testing frameworks for the Checkout and Payment flows to mitigate their high risk profile and historically proven defect density.
* **Documented Acceptance Bounds:** Institute explicit, written acceptance criteria (AC) for edge cases—such as session timeouts and maximum boundary inputs—to eliminate business logic ambiguity during test script formulation.
* **CI Integration Contract Testing:** Adopt an API contract testing tool embedded directly inside the active CI pipeline to catch breaking payload alterations (like `API-003`) automatically before UI deployment cycles compile.
* **Responsive Definition of Done (DoD):** Mandate a verified multi-browser mobile-viewport execution grid sign-off as a requirement within the engineering *Definition of Done* for all profile or core navigation alterations.
* **Isolated Timezone Unit Testing:** Shift date-parsing and timezone manipulation logic validation (`BUG-012`) upstream into dedicated backend unit test coverage modules, rather than relying solely on late-stage exploratory UI evaluation.