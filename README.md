# PolyPredict — Final Design Report

**Prediction Market Sentiment Trading System**  
University of Cincinnati | CS 5001 | Fall 2026 | Assignment #10  
December 2, 2026

## Table of Contents

1. [Team names including the advisor, and a project abstract](#1-team-names-including-the-advisor-and-a-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team names including the advisor, and a project abstract

| Name | Role |
|---|---|
| Vinesh Murikinati | Team member — Collector, Shift Detector, AI Engine; QA/Test Lead |
| Charlie Crocker | Team member — Signal Generator, Storage, Dashboard |
| Nikitha Murikinati | Project advisor |

**Project abstract**

PolyPredict is a local research system that uses Polymarket probability shifts and related news to identify publicly traded companies that may be affected by real-world events. A local AI model generates explainable stock signals, which are used to create simulated positions and track actual stock performance over the following weeks or months. No real money is traded.

## 2. Project Description

Prediction markets aggregate expectations about real-world events. A large change in an event's estimated probability may indicate new information relevant to companies or industries. PolyPredict is designed to investigate whether those changes, combined with relevant news and stock data, can produce useful hypotheses about subsequent equity performance.

The system collects Polymarket observations through WebSockets, validates and stores them, detects significant probability changes, and uses a locally hosted Qwen3.5 9B model to identify potentially affected companies. The Signal Generator validates the analysis against stock data and produces explainable research signals. Simulated stock positions are recorded and monitored using actual future price observations over a predetermined holding period. A local dashboard displays the source data, analysis, signals, and available outcomes.

The project is for academic research, not live trading or investment advice. The team will not trade Polymarket contracts, use real capital, promise profitable predictions, or substitute historical replay for the prospective observation period. Historical fixtures may be used to test software behavior only. At Expo, the intended demonstration is the creation and monitoring of simulated positions; outcomes requiring additional months will remain pending.

**Technology and scope:** Python, FastAPI, SQLite, a lightweight HTML/JavaScript dashboard, local Qwen inference, and free data access. The application is planned for localhost on existing equipment. No authentication or external deployment is in scope. Stock and news provider selection remains open.

**Fall status:** Requirements, design, test planning, ethics documentation, and presentation are documented. Application implementation and execution testing are planned for Spring 2027; no passing tests or measured investment outcomes are claimed.

Supporting document: [Project Description](Project-Description.md).

## 3. User Stories and Design Diagrams

### Stakeholders and user stories

| ID | Stakeholder | User goal |
|---|---|---|
| US-01 | Market researcher (primary) | Identify significant prediction-market shifts and investigate potentially affected companies or industries. |
| US-02 | System administrator (secondary) | Preserve timestamped source data and monitor collection, failures, and recovery. |
| US-03 | Compliance/risk reviewer (hidden) | Trace research signals to their underlying data and AI analysis, and verify paper-only operation. |

**UC-01 — Analyze a Market Shift:** Given valid market history and available sources, compare observations, detect a shift, collect context, identify affected companies, validate stock signals, and record eligible simulated positions. Continue collecting price observations until the fixed holding period ends. If no shift is detected, retain the observations and continue monitoring. If analysis or a required provider fails, record the error and prevent an incomplete downstream signal or trade. A researcher can inspect saved evidence and distinguish pending outcomes from completed results.

Full source: [User Stories and Use Cases](User_Stories.md). The final UC-01 interpretation above supersedes the older backtesting step.

### D0 — High-level design

The system combines a processing pipeline with a client-server dashboard. The six component names below are used throughout this report; shortened names in older specifications refer to the same modules.

| Component (canonical name) | Purpose | Owner |
|---|---|---|
| Prediction Market Data Collector (Collector) | Receive, normalize, validate and persist Polymarket observations. | Vinesh |
| Sentiment Shift Detector (Shift Detector) | Compare saved observations and flag significant probability changes. | Vinesh |
| AI Analysis Engine (AI Engine) | Retrieve attributed context and produce validated company-impact hypotheses using local Qwen. | Vinesh |
| Trading Signal Generator (Signal Generator) | Validate ticker and price data, generate signals and manage simulated positions and future tracking. | Charlie |
| Data Storage (Storage) | Persist observations, evidence, analysis, signals, trades and audit records in SQLite. | Charlie |
| User Dashboard (Dashboard) | Display stored research, source lineage, simulated positions and pending or completed performance. | Charlie |

**D0 interface flow (final interpretation)**

```text
Polymarket --I1--> Collector --I2--> Shift Detector
                                      | I3
News / social sources --I4--> AI Engine --I5--> Signal Generator
                                                   ^ I6
                                             Stock price source
                                                   |
Signal Generator --I7--> Local paper simulator --I8--> Storage
Collector --I9--> Storage; AI Engine --I10--> Storage
Signal Generator --I11--> Storage --I12--> Dashboard
Future stock quotes --> Signal Generator --> Storage --> Dashboard
```

The paper simulator is a logical interface, not a live brokerage service. The final baseline uses a local simulated ledger; the old sandbox adapter is not required. The interface identifiers retain their original purposes. Full architecture and data-flow diagrams: [D0 High-Level Design](Design_Diagrams/D0_High_Level_Design.md).

### D1 — Detailed design and data model

The relational design preserves traceability from a market and its observations through detected shifts, analysis, company impacts, signals and simulated positions. The final logical record set combines the earlier ER model and the later specification as follows.

| Logical record | Main relationship or purpose |
|---|---|
| MarketEvent (MARKET) | Identifies a tracked event/outcome. |
| MarketObservation (MARKET_OBSERVATION) | References MarketEvent; unique event and UTC time; source ID retained. |
| SentimentShift (SENTIMENT_SHIFT) | References baseline and current observations of the same event. |
| NewsItem | Source-attributed context linked to the event and analysis evidence. |
| AnalysisResult (AI_ANALYSIS) | References shift and event; stores model, explanation, source IDs and status. |
| CompanyImpact (COMPANY_IMPACT) | References an analysis; stores candidate ticker/sector and rationale. |
| TradingSignal (TRADING_SIGNAL) | References analysis and event; stores ticker, direction, confidence and rationale. |
| PaperTrade (PAPER_TRADE) | References signal; stores entry, quantity, timestamps, status and eventual outcome. |
| SystemRun | Records processing and trade-attempt status, error category and audit identifiers. |

Future price observations must retain ticker, observed UTC time, price and source; a proposed tracking record linked to PaperTrade will be finalized in Spring before implementing the monitoring feature. Pending positions have no final profit/loss until the holding period ends. The detailed physical schema and migrations remain implementation work.

Full ER diagram, algorithm and interface designs: [D1 Detailed Design](Design_Diagrams/D1_Detailed_Design.md).

### D2 — Detailed behavior and interfaces

```text
Collect -> Validate -> Persist -> Detect shift
  Invalid input / timeout -> bounded retry or classified error
  No shift -> retain observations, continue monitoring
  Shift -> retrieve context -> local AI -> validate structured result
    Invalid result -> log failure, no actionable signal
    Valid result -> validate stock data -> generate signal
      Ineligible trade -> HOLD or reject, record reason
      Eligible trade -> save simulated position -> monitor future prices
        Missing price -> mark pending/stale, never invent a fill or outcome
        Holding period ends -> record outcome -> dashboard
```

The technical specification's local `/api` contract is the implementation baseline: `POST /api/shifts/analyze`, `GET /api/signals`, `POST /api/papertrades`; proposed reads include `/api/events`, `/api/runs` and `/api/analyses`. FastAPI validates JSON and exposes read-only dashboard data. The backend binds to `127.0.0.1`. Credentials remain in environment configuration. Errors are categorized and recorded without exposing secrets. Storage failures must not produce partial downstream records; if SQLite cannot accept a log, a redacted fallback log is needed for later reconciliation.

Full component behavior, lifecycle and error-flow diagrams: [D2 Detailed Design](Design_Diagrams/D2_Detailed_Design.md).

### Design conventions and baseline reconciliation

- D0 boxes identify components or external systems; labeled arrows are data interfaces I1–I12. D1 uses PK/FK/UK and crow's-foot relationships. D2 uses actions, decisions, labeled branches and explicit failure states.
- Use UTC ISO 8601 timestamps, stable identifiers, probabilities/confidence in [0,1], nonnegative volume and price, and positive trade quantities. Store financial values consistently (integer cents or an equivalent exact decimal representation). Preserve source IDs and input snapshots; enforce SQLite foreign keys.
- Apply REQ-02's absolute probability change of at least 0.10 within 60 minutes, inclusive. Older D1/D2 defaults of 0.05, 15 minutes and a mandatory volume increase are superseded; volume remains contextual data, not an additional acceptance gate. Select the baseline deterministically within the eligible window; finalize the exact selection policy before coding.
- Use SQLite only, $0 development spending, local simulated trading, and HTML/JavaScript. Older references to PostgreSQL, a $100 budget, React, `/api/v1` routes, sandbox orders, and historical evaluation as the project goal do not describe the final baseline.
- Adopt the logical names in the D1 summary above while retaining the D1 relationships. BUY/SELL/HOLD are research decisions; exits follow a predetermined holding period, rather than a changing AI exit rule. No short selling or live order routing is planned. The exact holding duration and free stock/news sources remain open decisions.

### Requirements, specification and testing

- [Requirements Document](Requirements_Document.md) — v1.1, October 30, 2026; functional and non-functional acceptance criteria.
- [Technical Specification](Technical_Specification.md) — v1.1; component contracts, data formats and architecture.
- [Test Plan](Test_Plan.md) — v1.1, November 4, 2026; fixtures, test cases, release gates and Spring schedule.

The following matrix retains all original requirement and test IDs, includes every detailed test case in the existing test plan, and defines the three previously reserved Could cases below. The $0 rule supersedes the earlier CON-01 cost ceiling. All cases are planned, not executed.

### Traceability matrix

| Requirement | Acceptance criterion (summary) | Design component / element | Test cases |
|---|---|---|---|
| REQ-01 (M) | Unique, valid observations persisted | D0 Collector; D1 Storage / MarketObservation | TC-001, 019, 020 |
| REQ-02 (M) | Absolute shift ≥0.10 within ≤60 min; linked observations | D1 Shift Detector / SentimentShift; D2 boundary | TC-002, 021, 022 |
| REQ-03 (M) | Valid structured AI analysis with evidence | D1 AI Engine / AnalysisResult; D2 validation | TC-003, 023, 024 |
| REQ-04 (M) | Complete signal; confidence 0–1; no incomplete action | D2 Signal Generator; D1 TradingSignal | TC-004, 025, 026 |
| REQ-05 (S) | Latest 20 per category with times and rationale | D2 Dashboard; D1 Storage | TC-005, 027, 028 |
| REQ-06 (S) | Valid simulated trade persisted; zero live orders | D2 Signal Generator / paper flow; D1 PaperTrade | TC-006, 029, 030 |
| REQ-07 (S) | Classified failures logged; no partial downstream records | D2 failure paths; D1 SystemRun | TC-007, 031, 032 |
| REQ-08 (S) | At most 10 context records with timestamp and source | D0 I4; D1 AI Engine / NewsItem | TC-008, 033, 034 |
| REQ-09 (C) | Read-only event/time filtering | D2 Dashboard; D1 Storage / GET signals | TC-009* |
| REQ-10 (C) | Repeatable date-range simulated P/L summary from saved prices | D2 Signal Generator / Dashboard; D1 PaperTrade | TC-010* |
| NFR-01 (S) | ≥95 of 100 local reads within 2 s | D2 Dashboard; local API / Storage | TC-011, 035, 036 |
| NFR-02 (M) | 20/20 malformed inputs rejected; zero leaked credentials | D2 Collector, AI Engine, API validation | TC-012, 037, 038 |
| NFR-03 (C) | ≥4 of 5 first-time testers find rationale within 90 s | D2 Dashboard / research walkthrough | TC-013* |
| NFR-04 (S) | ≥99/100 observations after five disconnects; no corruption | D2 Collector retry; D1 Storage | TC-014, 039, 040 |
| NFR-05 (S) | 25/25 trade attempts audited | D2 Signal Generator; D1 SystemRun | TC-015, 041, 042 |
| CON-01 | $0 spending; no required paid dependencies | D0 local deployment / Storage / Collector | TC-016 |
| CON-02 | Paper only; no real capital or live orders | D2 paper-only guard; D1 PaperTrade | TC-017 |
| CON-03 | Local credentials; validated untrusted input | D2 Collector / AI Engine / API | TC-018 |

M = Must; S = Should; C = Could. Test numbers after the first in a cell use the same `TC-` prefix. * Deferred case, defined in this report; outside the mandatory Spring acceptance gate.

**Deferred test definitions (supplement to Test Plan v1.1)**

| Test | Procedure | Expected result |
|---|---|---|
| TC-009 | Seed signals for two events and several UTC timestamps. Query by event and time range; compare database before/after. | Only matching signals returned; empty result for no match; no writes. |
| TC-010 | Seed two closed simulated positions with saved entry/exit prices and one pending position. Request the same date-range summary twice. | Identical count and P/L for closed trades; pending outcome not counted as realized P/L. |
| TC-013 | Five first-time student testers independently locate a signal and open its rationale; time each attempt. | At least four complete within 90 seconds. |

**TC-016 amendment:** Review the cost ledger and required dependencies. Pass only if total project spending is $0 and all required dependencies can be used without payment. Existing equipment is not a new expense.

**Coverage check:** 10 functional requirements, 5 non-functional requirements and 3 constraints map to the six design components and 42 unique test IDs (TC-001–TC-042). No requirement or numbered test is unmapped in this report. The existing plan defines 39 cases; the three deferred definitions above complete the mapping. All 15 Must cases must pass; Should failures must be documented; unresolved critical, security, data-integrity or live-trading defects block release. No tests have been run.

**Companion-file synchronization:** This report records the final design interpretation and the supplemental tests; the linked historical source files have not yet been edited to reflect all changes. Before tagging the release, apply these corrections to the requirements, D1/D2, specification, test plan and earlier user stories, task list and project description. Confirm matching component names, data contracts, thresholds and test definitions in those files.

## 4. Project Tasks and Timeline

The team divided responsibility equally: five implementation tasks per member, with integration, reviews and testing shared. The Fall semester focused on the design; the following tasks are scheduled for Spring.

| Task | Planned work | Owner |
|---|---|---|
| T1 | SQLite schema and storage interfaces | Charlie |
| T2 | Polymarket collection and input validation | Vinesh |
| T3 | Probability-shift detection | Vinesh |
| T4 | Local AI analysis and structured output | Vinesh |
| T5 | Stock signal generation | Charlie |
| T6 | News/social context and source attribution | Vinesh |
| T7 | Simulated stock positions and prospective tracking | Charlie |
| T8 | Local dashboard and performance display | Charlie |
| T9 | Collector, detector and AI integration tests | Vinesh |
| T10 | Storage, signal and dashboard acceptance tests | Charlie |

**Spring 2027 proposed milestones** (from the test plan and presentation; subject to team confirmation):

| Milestone | Target | Deliverable |
|---|---|---|
| S1 | Jan 22–29 | Environment, database, collection and initial security checks |
| S2 | Feb 5 | Shift detector and local AI verification |
| S3 | Feb 19 | Context retrieval and signal contracts |
| S4 | Mar 5 | Paper simulation and dashboard |
| S5 | Mar 19–26 | Integrated pipeline and initial prospective monitoring |
| S6 | Apr 2 | Acceptance, failure and student walkthrough tests |
| S7 | Apr 16 | Regression tests and critical-defect closure |
| S8 | Apr 23–30 | Final smoke test, evidence and Expo handoff |

The ranges reconcile the detailed test-plan checkpoints with the broader presentation targets of January 29, March 26 and April 30. Multi-month outcomes may extend beyond Expo; the demonstration will show the workflow and label incomplete tracking periods accurately.

Supporting documents: [Task List](Tasklist.md), [Team Contract](Team_Contract.md), [Planning folder](Planning), and [Test Plan — schedule](Test_Plan.md#7-test-schedule).

### Readiness for Spring 2027

The least certain design element is whether local AI can consistently identify relevant stock tickers with useful, source-supported explanations under hardware and free-data limits. Vinesh will first test the model on controlled shifts, record structured-output success and inference times, and manually review evidence/tickers. Charlie will verify price-source availability, signal validation and the simulated position lifecycle. Both will agree on the exact holding period and price-observation rules before monitoring begins. They will then run the end-to-end pipeline and preserve time-stamped evidence. A valid schema is not proof of a correct market prediction; eventual outcomes will be evaluated separately using future observations.

## 5. ABET Concerns Essay

**Ethical, societal and economic considerations.** PolyPredict examines financial-market hypotheses. Incorrect or overstated AI explanations could lead readers to assume a causal relationship between an event and a stock's price. The dashboard will distinguish a research hypothesis from a confirmed outcome, preserve its rationale and source information, and avoid claims of guaranteed returns. All trading is simulated; the project does not handle real money or execute brokerage orders. Prediction-market participants may have biased or incomplete information, and the local model may reproduce those biases. The team will review evidence quality and report limitations instead of presenting confidence scores as calibrated investment probabilities.

**Privacy, security and legal considerations.** Only the two team members are intended operational users. No personal information is collected by the application. The system uses a localhost-only backend, environment-held credentials, ignored `.env` files and strict validation of external data. Source text is treated as untrusted data, not instructions. The team will verify localhost binding, scan the repository history for secrets and check provider terms and model licensing before use. The repository has an MIT license; third-party software and data remain governed by their respective terms. The design does not claim regulatory certification. Non-sensitive demo data may be retained for reproducibility.

**Environmental and practical constraints.** The project uses existing computers, free software and local inference to avoid new equipment purchases, cloud hosting charges and unnecessary data transfers. Local model execution still consumes energy and compute resources; the system should analyze flagged shifts rather than repeatedly running inference on every observation. Free data providers may impose rate limits and incomplete coverage, which must be handled through bounded retries and transparent warnings. The team will prioritize safe, reproducible operation over throughput or excessive complexity.

Supporting documents: [Constraints Essay](Constraints_Essay.md), [Ethics Statement](Ethics_Statement.md), [Repository License](LICENSE).

## 6. PPT Slideshow

The Fall 2026 presentation introduces the project objective, team, user stories, D0 design, constraints, current progress, Spring milestones, work division and Expo plan. It emphasizes prospective stock tracking and the distinction between Fall design and Spring implementation.

[Final PolyPredict PowerPoint slideshow](Presentation/PolyPredict_Presentation_Final.pptx) | [Advisor Feedback](Presentation/Advisor_Feedback.md)

The November 17 review prompted revisions to emphasize long-term performance, clarify the data flow, add implementation dates, prioritize essential features and show a realistic Expo demonstration. Historical examples cannot replace future observation.

## 7. Self-Assessment Essays

### Vinesh Murikinati

This semester, I focused on designing the data collection, sentiment shift detection, and AI analysis parts of PolyPredict. Charlie and I divided the work equally, with each of us responsible for three major components and five implementation tasks. My work involved determining how we would collect Polymarket data, identify meaningful probability changes, and use a local AI model to identify companies that may be affected. I also contributed to the requirements, technical design, test planning, ethics documentation, and presentation. Working on these documents helped me understand how the different components need to communicate and how important it is to define their inputs and outputs before implementation.

One decision I am proud of is using Polymarket as an event-information source while focusing on the actual future performance of stocks rather than trading prediction-market contracts. I also think choosing a locally run model and free tools was important because it keeps the project within our $0 budget. If I were to do something differently, I would start validating the external data sources and local model earlier. We have a documented design, but the actual model performance and reliability of the data sources still need to be tested. Next semester, my main focus will be implementing these components, testing them with controlled inputs, and working with Charlie to ensure that the complete pipeline functions correctly.

### Charlie Crocker

This semester, I focused on designing the signal generation, data storage, and dashboard parts of PolyPredict. Vinesh and I divided the project equally so that we could each focus on specific components while still working together on the overall design. My responsibilities involve determining how the system stores market and analysis data, how it generates simulated stock signals, and how the dashboard will display the information and results. The design process helped me understand the importance of defining consistent data formats and relationships between components, especially when a signal needs to be traced back to the original market observations and AI analysis.

One decision I am proud of is designing the system around persistent records that allow us to track simulated positions and review the reasoning behind each signal. Using SQLite also keeps the storage design manageable without requiring a paid database service. If I were to approach the semester differently, I would spend more time testing the proposed data and interface contracts earlier so that we could identify integration issues before starting the Spring implementation. The part of the design I am least certain about is the long-term tracking process, particularly handling missing price data and determining when a simulated position should be marked complete. Next semester, I plan to implement and test these components and work with Vinesh to ensure that the final system produces consistent and traceable results.

## 8. Professional Biographies

**Vinesh Murikinati** is a Computer Science undergraduate at the University of Cincinnati with experience in software engineering, embedded systems and data engineering through co-op work. His technical interests include artificial intelligence, software development and data-driven applications. In PolyPredict, he is responsible for prediction-market data collection, sentiment shift detection and the local AI analysis engine, as well as coordinating the test plan and integration of his components.

**Charlie Crocker** is an Information Technology undergraduate at the University of Cincinnati. In PolyPredict, he is responsible for designing the trading signal generator, data storage and user dashboard. His role focuses on organizing and maintaining research data, converting AI analysis into validated simulated stock signals, and displaying the information and long-term tracking results in an accessible interface. He shares responsibility for system integration and validation with Vinesh.

## 9. Budget

No project expenses have been incurred by either team member. The development budget is $0, and no donated items, equipment, software or services were received. Both members are using equipment they already own and freely available software or data access.

| Item | Source | Expense to date |
|---|---|---:|
| Development computers | Existing team-owned equipment | $0 |
| Python, FastAPI, SQLite and development tools | Free software | $0 |
| Local Qwen model | Free model distribution (Hugging Face) | $0 |
| Polymarket data | Free WebSocket access | $0 |
| Stock/news data | Free access planned; providers not yet finalized | $0 |
| Hosting | Local computer; no paid cloud service | $0 |
| Donated items | None; no donor or donated value | $0 |
| **Total expenses** | | **$0** |

Existing equipment is not a donation or a new expense. The team must confirm that the selected stock and news providers remain usable without cost. Simulated trading amounts are not project expenditures.

## 10. Appendix

### Repository and references

- [Shared PolyPredict GitHub repository](https://github.com/Vinim05/Vinesh_Capstone) — the single team repository; no separate Charlie repository.
- [Team Contract](Team_Contract.md), [Project Description](Project-Description.md), [Task List](Tasklist.md), [Planning folder](Planning).
- [User Stories](User_Stories.md), [D0](Design_Diagrams/D0_High_Level_Design.md), [D1](Design_Diagrams/D1_Detailed_Design.md), [D2](Design_Diagrams/D2_Detailed_Design.md).
- [Requirements](Requirements_Document.md), [Technical Specification](Technical_Specification.md), [Test Plan](Test_Plan.md).
- [Constraints Essay](Constraints_Essay.md), [Ethics Statement](Ethics_Statement.md), [License](LICENSE).
- [Final Presentation](Presentation/PolyPredict_Presentation_Final.pptx), [Advisor Feedback and Meeting Notes](Presentation/Advisor_Feedback.md).
- Technical resources: [Polymarket documentation](https://docs.polymarket.com/), [FastAPI documentation](https://fastapi.tiangolo.com/), [SQLite documentation](https://www.sqlite.org/docs.html), [Hugging Face](https://huggingface.co/). ChatGPT was used for planning and drafting assistance; the team is responsible for review and verification.

### Meeting records and advisor feedback

| Date | Participants / record | Outcome |
|---|---|---|
| Oct 28, 2026 | Team advisor design review; documented in the technical specification | Positive review of the project design; no specific changes recorded at that meeting. |
| Nov 17, 2026 | Both members and Nikitha Murikinati; Teams; 35 minutes | Clarified prospective stock monitoring, flow, Spring milestones, feature priorities and Expo limitations. |
| Nov 18, 2026 | Presentation rehearsal; Vinesh presenter | Rehearsal duration 7:12; design presentation timing reviewed. |

See [Advisor Feedback](Presentation/Advisor_Feedback.md) and [Technical Specification](Technical_Specification.md#7-advisor-review-record) for supporting records.

### Evidence of effort and contributions

Both members report more than 45 hours of Fall 2026 effort and an equal overall workload. The contribution summaries below identify work areas and supporting artifacts, not estimated hour allocations.

| Member | Reported effort | Supporting design evidence |
|---|---|---|
| Vinesh Murikinati | More than 45 hours | D0–D2 Collector, Shift Detector and AI Engine responsibilities; T2, T3, T4, T6, T9; requirements, test plan, presentation and advisor revisions. |
| Charlie Crocker | More than 45 hours | D0–D2 Signal Generator, Storage and Dashboard responsibilities; T1, T5, T7, T8, T10; shared requirements, design and testing preparation. |

The [repository](https://github.com/Vinim05/Vinesh_Capstone) lists 47 commits at the time of review. Commit history and linked meeting notes document activity but do not independently establish hours. The individual weekly notebooks must substantiate each member's total and cross-check contributions against commits and meeting records. Intended paths are `notebooks/murikinati_notebook.md` and `notebooks/crocker_notebook.md`; add working links once those separately required documents are committed. Exact hours and week-by-week evidence have not been supplied for this report.

### Final handoff checklist

- Synchronize the companion documents with the Section 3 baseline and incorporate the three deferred test definitions into Test Plan v1.1 or a new revision.
- Review and approve each member's self-assessment essay; confirm proposed Spring milestones and open implementation decisions.
- Commit both separately prepared notebooks, attach the hour evidence and verify all relative links from a fresh clone.
- Commit this README at the repository root, tag the final reviewed commit `cs5001-final`, and submit the repository link and PDF export. Individual assessment and advisor assessment are separate submissions.
