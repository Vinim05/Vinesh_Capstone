# PolyPredict — Design Notebook

**Student:** Vinesh Murikinati  
**Team member:** Charlie Crocker  
**Advisor:** Nikitha Murikinati  
**Course:** CS 5001 | University of Cincinnati | Fall 2026  
**Project:** Prediction Market Sentiment Trading System  
**Responsibilities:** Data Collector, Shift Detector, AI Engine, QA/Test Lead

Record basis: All 14 weekly entries are reconstructed from project documents and discussions. Hours are reasonable estimates, not contemporaneous time logs; review and confirm them against personal records before submission.

## Week 1 — Project brainstorming

**Work completed:** I explored possible capstone ideas involving AI and financial data with Charlie. I focused on how prediction markets could provide information about real-world events and how that information might relate to publicly traded companies.

**Decisions made:** We narrowed the direction to a data-driven research project that would use AI to analyze events rather than simply display market information.

**Hours:** 2 (estimated)

**Blockers:** The project idea still needed a defined scope and a feasible way to access the data.

**Supporting records:** [Project Description](../Project-Description.md)

## Week 2 — Project selection and feasibility

**Work completed:** I researched how prediction-market probabilities could be collected and used as inputs to an AI analysis system. I worked with Charlie to establish the project direction and divide responsibilities.

**Decisions made:** We selected PolyPredict and decided to use simulated stock positions rather than risk real money. We planned to share the workload equally.

**Hours:** 3 (estimated)

**Blockers:** We still needed to determine which data sources and AI tools would be practical for a student project.

**Supporting records:** [Team Contract](../Team_Contract.md) · [Project Description](../Project-Description.md)

## Week 3 — Project scope and constraints

**Work completed:** I worked on defining the problem PolyPredict would address, its intended users, and the practical constraints on the design. I considered the costs of data access, local development, and AI inference.

**Decisions made:** We limited the project to research and paper trading, with a focus on free tools and existing equipment rather than paid infrastructure.

**Hours:** 3 (estimated)

**Blockers:** The availability of free news and stock-price data and the local model requirements were not yet confirmed.

**Supporting records:** [Project Description](../Project-Description.md) · [Constraints Essay](../Constraints_Essay.md)

## Week 4 — User stories and use cases

**Work completed:** I contributed to the user stories and the main use case for analyzing a prediction-market shift. I considered the information a researcher needs to understand a signal and the error information an administrator needs to monitor the system.

**Decisions made:** We identified the market researcher, system administrator, and compliance/risk reviewer as stakeholders. We decided signals should retain their supporting evidence and remain paper-only.

**Hours:** 3 (estimated)

**Blockers:** The user stories needed to be translated into specific component responsibilities and measurable requirements.

**Supporting records:** [User Stories](../User_Stories.md)

## Week 5 — D0 high-level design

**Work completed:** I worked on the high-level architecture, focusing on the Data Collector, Shift Detector, and AI Engine. I helped define how Polymarket observations, contextual news, and AI analysis would move through the system and connect to Charlie’s components.

**Decisions made:** We organized the system into six main components and defined the interfaces I1–I12. We split the component responsibilities equally and kept integration as shared work.

**Hours:** 4 (estimated)

**Blockers:** The exact data formats and behavior when an external source failed still needed to be defined.

**Supporting records:** [D0 High-Level Design](../Design_Diagrams/D0_High_Level_Design.md)

## Week 6 — D1 detailed design

**Work completed:** I worked on the detailed design of the collection, shift detection, and AI analysis workflow. I considered how market observations would be linked to events and how the detector and AI Engine would pass structured data to the next component.

**Decisions made:** We used timestamped records and consistent identifiers so that analyses and signals could be traced back to their source observations. We planned structured AI output rather than relying on unrestricted text.

**Hours:** 4 (estimated)

**Blockers:** The exact model output format, external data contracts, and local inference performance still needed validation.

**Supporting records:** [D1 Detailed Design](../Design_Diagrams/D1_Detailed_Design.md)

## Week 7 — D2 detailed design and peer review

**Work completed:** I contributed to the D2 behavior design and reviewed how the pipeline should respond to invalid inputs, provider timeouts, and unusable AI output. I considered feedback from the peer review concerning measurable metrics and interface detail.

**Decisions made:** We planned bounded retries and classified error records, with invalid results prevented from producing incomplete signals or simulated trades.

**Hours:** 4 (estimated)

**Blockers:** Some acceptance thresholds and concrete API schemas needed further clarification before implementation.

**Supporting records:** [D2 Detailed Design](../Design_Diagrams/D2_Detailed_Design.md) · [Peer Review Notes](../Design_Diagrams/Peer_Review_Notes.md)

## Week 8 — Task division and timeline

**Work completed:** I worked with Charlie to divide the implementation tasks, identify dependencies, and plan the order of development. My assigned tasks included collection, detection, AI analysis, context retrieval, and integration testing of my components.

**Decisions made:** We split the ten planned implementation tasks evenly and planned shared integration and review. The data pipeline needed to be established before full end-to-end testing.

**Hours:** 4 (estimated)

**Blockers:** Provider selection and the time needed for integration were still uncertain. Implementation tasks remained planned rather than completed.

**Supporting records:** [Task List](../Tasklist.md) · [Planning](../Planning)

## Week 9 — Requirements and technical specification

**Work completed:** I contributed to consolidating the requirements and technical specification, including functional and nonfunctional requirements, component interfaces, and requirement-to-design mappings. I reviewed the measurable acceptance criteria and the advisor feedback recorded for October 28.

**Decisions made:** We used stable requirement IDs, MoSCoW priorities, and measurable criteria, including a probability shift of at least 0.10 within 60 minutes in the specification baseline.

**Hours:** 5 (estimated)

**Blockers:** The news and stock providers were still undecided, and detailed tests had to be defined for the requirement IDs.

**Supporting records:** [Requirements Document](../Requirements_Document.md) · [Technical Specification](../Technical_Specification.md)

## Week 10 — Test plan and acceptance criteria

**Work completed:** As QA/Test Lead, I worked on the test plan, covering normal behavior, edge cases, malformed input, provider failures, and the connection between requirements and test IDs. I planned deterministic mocked inputs for my three components and local integration checks.

**Decisions made:** We prioritized Must and Should requirements, required all Must tests to pass, and planned to document Should failures. We selected an isolated SQLite test database and controlled provider/model responses.

**Hours:** 5 (estimated)

**Blockers:** Application code was not ready for execution testing. Three Could requirements were deferred from the mandatory acceptance cycle.

**Supporting records:** [Test Plan](../Test_Plan.md)

## Week 11 — Ethics, security and budget

**Work completed:** I worked on the ethics and security documentation, including the risks of presenting AI-generated financial hypotheses, handling external inputs, and protecting credentials. I reviewed the project budget and local deployment scope.

**Decisions made:** We clarified the $0 budget, SQLite-only storage, local Qwen inference, localhost-only access, no collection of personal information, and no live trading. We planned to keep credentials out of Git.

**Hours:** 3 (estimated)

**Blockers:** The repository secret scan, provider terms, and localhost enforcement still needed verification during implementation.

**Supporting records:** [Ethics Statement](../Ethics_Statement.md) · [Constraints Essay](../Constraints_Essay.md)

## Week 12 — Presentation preparation

**Work completed:** I worked on preparing the Fall design presentation, organizing the architecture, constraints, project status, timeline, and division of work. I focused on communicating what the system would do and how actual stock performance would be evaluated.

**Decisions made:** We clarified that the Fall semester was focused on design and planning, with implementation and testing scheduled for Spring 2027. We planned to show the setup and monitoring workflow at Expo.

**Hours:** 4 (estimated)

**Blockers:** We needed to clarify how to present a long-term research objective when the final performance data would not be available immediately.

**Supporting records:** [Final Presentation](../Presentation/PolyPredict_Presentation_Final.pptx)

## Week 13 — Advisor feedback and final presentation

**Work completed:** I participated in the November 17 advisor meeting with Charlie, reviewed feedback, and revised the slides to clarify prospective stock tracking, component data flow, Spring milestones, and feature priorities. I rehearsed on November 18 and prepared to present without Charlie.

**Decisions made:** We kept the focus on observing actual future stock performance. Historical replay would not replace that research goal. We proposed Spring milestones for setup, implementation, integration, and testing.

**Hours:** 5 (estimated)

**Blockers:** The long-term results cannot be demonstrated until enough future price data is collected. The Spring milestone dates and exact holding period still needed confirmation.

**Supporting records:** [Advisor Feedback](../Presentation/Advisor_Feedback.md) · [Final Presentation](../Presentation/PolyPredict_Presentation_Final.pptx)

## Week 14 — Final design report and handoff

**Work completed:** I worked on organizing the final design report, reviewing the requirements, design diagrams, test plan, budget, presentation, and supporting documentation. I reviewed the traceability matrix and the remaining inconsistencies between earlier design documents and the final project direction.

**Decisions made:** The final report retains the requirement and test IDs, includes supplemental definitions for the deferred tests, and clarifies the $0 budget and prospective tracking objective. Implementation remains scheduled for Spring.

**Hours:** 4 (estimated)

**Blockers:** The companion documents still need to be synchronized with the final baseline. Free data-provider reliability, local AI quality, and the future price-tracking details remain open.

**Supporting records:** [Final Design Report](../README.md) · [Test Plan](../Test_Plan.md)

## Semester summary

**Total hours: 53 (estimated)**

This semester, I focused on the design of the Data Collector, Shift Detector, and AI Engine, while Charlie focused on signal generation, storage, and the dashboard. We divided the workload equally and worked together on the overall design and documentation. I learned how important it is to define component interfaces, measurable requirements, and failure handling before implementation. One of the main decisions was to use prediction-market shifts and local AI to identify stocks and track their actual future performance through simulated positions. Next semester, I plan to validate the data sources and local model, implement my assigned components, and work with Charlie on integration and testing. No application implementation or execution-test results are claimed for the Fall design phase.
