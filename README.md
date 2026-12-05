# lost-deal-blind-spots-salesforce
Salesforce Capstone Project: Lost Deal Blind spots
# Lost Deal Blind Spots — Salesforce Capstone Project

## 1. Executive Summary & Problem Statement
Sales teams often track closed-won deals closely while losing visibility into why opportunities stall, slip across stages, or end up closed-lost. **Lost Deal Blind Spots** is a Salesforce capstone solution designed to surface hidden bottlenecks, stage-exit gaps, owner follow-up delays, and root causes behind lost deals so sales leaders can act before revenue leaks out of the pipeline.

### Core Business Objectives
* Capture structured reasons, stage context, and competitive/process signals when deals stall or are lost.
* Enforce consistent data entry and stage progression through declarative automation and platform logic.
* Protect sensitive pipeline and deal records using role hierarchies, profiles/permission sets, and sharing rules.
* Deliver actionable reports and dashboards highlighting blind spots by sales rep, stage, region, and loss reason.

---

## 2. Solution Architecture & Design Overview
The solution follows a modular Salesforce architecture combining standard/custom data modeling, declarative process automation, custom Apex/LWC/MVC layers where complex logic or custom UI is needed, and analytical reporting.

### High-Level Architecture
* **Presentation Layer:** Lightning Record Pages, Dynamic Forms/Lightning App Builder layouts, Path/guidance components, and custom Lightning Web Components (LWCs) / Visualforce or MVC-style controllers where tailored interaction is required.
* **Automation & Business Logic Layer:** Record-Triggered Flows, Screen Flows, validation rules, and Apex classes/triggers (following bulkification and separation-of-concerns best practices) to prevent incomplete stage transitions and log blind-spot indicators.
* **Data & Security Layer:** Normalized custom objects and relationships extending standard sales objects (`Account`, `Contact`, `Opportunity`), governed by Organization-Wide Defaults (OWD), Role Hierarchy, Permission Sets, and Sharing Rules.
* **Analytics Layer:** Salesforce Reports and Dashboards tracking win/loss ratios, stalled opportunities, stage conversion drop-offs, and top blind-spot drivers.

---

## 3. Data Model & App Configuration
* **Core Objects & Relationships:** Connects deal/opportunity tracking with blind-spot diagnostic records, stage-transition/risk checkpoints, and stakeholder/competitor context using Lookup and Master-Detail relationships where appropriate.
* **Key Fields & Attributes:** Captures primary loss reason, secondary contributing factor, competitor/pricing/product/process gap indicators, days in current stage, next-step status, and risk severity.
* **App & UI Configuration:** Configured a dedicated Salesforce Lightning App, custom tabs, compact layouts, page layouts, and Lightning record pages tailored to sales reps and sales managers.

---

## 4. Multi-Tier Security Model
* **Organization-Wide Defaults (OWD):** Set baseline record access so sensitive pipeline and diagnostic records are not overly exposed by default.
* **Role Hierarchy & Sharing:** Enabled managers to view and analyze team records while restricting unauthorized cross-team edits.
* **Profiles & Permission Sets:** Separated standard sales rep capabilities from manager/admin configuration and reporting permissions using granular Permission Sets.

---

## 5. Declarative Automation & Apex / Platform Logic
* **Flows & Validation Rules:** Automated field updates, follow-up task creation, risk/blind-spot flagging, and required-field checks before critical stage changes.
* **Apex & Platform Logic:** Implemented bulkified Apex logic and test classes (`@isTest`) to handle complex calculations, multi-record processing, or error handling cleanly without hitting governor limits.
* **Lightning Web Components (LWC) & MVC:** Built interactive UI components and controller/service patterns to give users a streamlined view of blind-spot risks and recommended next actions.

---

## 6. Reporting & Analytics (Blind-Spot Insights)
* **Lost Deal Breakdown by Reason & Stage:** Identifies which stages lose the most pipeline value and which root causes recur most often.
* **Stalled & At-Risk Deals Tracker:** Highlights deals sitting idle or missing next steps before they turn into closed-lost records.
* **Rep & Segment Comparison:** Helps managers coach reps on recurring objections, qualification gaps, and competitive losses.

---

## 7. Source Control, Deployment & Testing
* **Repository Structure:** Organized Salesforce project metadata and documentation in Git (`main` branch) with a `README.md` and design notes.
* **Org Deployment & Tests:** Metadata retrieved/structured for SFDX/Salesforce CLI deployment into a Developer Edition org, with Apex unit tests and functional flow/UI checks executed to verify behavior.

---

## 8. Business Demo (`PS_Demo`) Walkthrough Guide (15–20 Minutes)
1. **Introduction & Architecture (~2 mins):** Business problem, lost-deal blind spots concept, data model, and security design.
2. **Live Business Journey (~10 mins):** End-to-end walkthrough of creating/updating a deal, hitting validation/automation rules, logging blind-spot details, and seeing status/UI updates live.
3. **Technical Q&A & Implementation Details (~4 mins):** Design trade-offs (Flows vs. Apex, security model, LWC/MVC structure, and test coverage).
4. **Dashboard & Analytics Close (~2–4 mins):** Reviewing reports and dashboards to show how leaders spot and resolve blind spots.

