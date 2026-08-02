# Prathamesh Sable — Product Management & Business Analysis Portfolio

This recruiter-facing portfolio presents two working Android products—**HomeyB** and **Parky**—and the product management, business analysis, technical delivery, and operational judgement demonstrated through them.

**Best fit roles:** Associate Product Manager · Technical Business Analyst · Product Operations Analyst · Product Associate · Implementation / Functional Analyst

| Product | Problem addressed | My role | Evidence |
| --- | --- | --- | --- |
| **HomeyB** | Privacy-aware hyperlocal discovery and communication | Co-Founder & Product Lead | [Case study](case-study/HomeyB_Case_Study.md) · [PRD](artifacts/Product_Brief_and_PRD.md) · [Requirements](artifacts/User_Stories_and_Acceptance_Criteria.md) · [UAT](artifacts/UAT_Plan_and_Test_Cases.csv) |
| **Parky** | Remembering a parked vehicle without accounts, cloud storage, or mandatory maps | Independent Product Builder | [Case study](portfolio/Parky_Case_Study.md) · [Full product repository](https://github.com/Prathamesh-S/Parky) |

For a capability-by-capability view, see the [skills evidence matrix](portfolio/Skills_Evidence_Matrix.md).

---

## HomeyB

HomeyB is a privacy-aware hyperlocal Android product that helps people discover nearby users, ask location-relevant questions, share timely updates, and continue useful interactions through mutual consent.

I took the product from an ambiguous opportunity—how can people safely communicate with others around them right now?—to a defined MVP and functioning Android prototype. This repository presents selected product-management and business-analysis work behind that journey.

> HomeyB is a jointly owned, early-stage product. I lead product definition and technical execution; my co-founder contributes feature input, physical-device testing, release validation, and Play Console coordination. Source code, backend configuration, and production credentials are maintained separately from this public evidence repository.

## Product demo

[Watch the controlled prototype walkthrough](media/homeyb-prototype-walkthrough.mp4)

The walkthrough uses test data. Names, posts, counts, and interactions shown are not claims of customer adoption.

<p>
  <img src="media/01-nearby-discovery.png" alt="Nearby discovery" width="220">
  <img src="media/02-interest-hives.png" alt="Interest Hives" width="220">
  <img src="media/03-activity-inbox.png" alt="Activity inbox" width="220">
  <img src="media/04-connections.png" alt="Consent-based connections" width="220">
</p>

## The problem

People regularly need information or interaction tied to their immediate surroundings: whether a facility is open, what is causing a delay, where to find a service, or who nearby shares an activity. Broad social feeds and closed groups are not designed for immediate, location-dependent needs.

HomeyB explores a temporary social layer centered on a user's approximate present location while avoiding exact-location exposure and unsolicited private contact.

## My role

Co-Founder & Product Lead, covering:

- problem framing and product strategy;
- target users, jobs-to-be-done, and user journeys;
- MVP definition, prioritization, and non-goals;
- PRD, business rules, user stories, and acceptance criteria;
- privacy, safety, abuse-prevention, and retention decisions;
- functional investigation, UAT design, and release validation;
- product metrics, experiment design, scale, and cost analysis.

My co-founder contributed feature suggestions, multi-device testing, defect feedback, release validation, and developer-account coordination. This portfolio describes my own work and does not imply that every contribution was completed alone.

## Product surfaces

1. **Nearby** — active people within a selected radius, shown with approximate distance.
2. **Live Buzz** — short-lived conversation anchored to the sending area.
3. **Interest Hives** — controlled local topics such as sports, study/work, friends, and local help.
4. **Local Highlights** — Questions, Updates, Recommendations, and Lost & Found with suitable lifetimes.
5. **Connections and Activity** — mutual-consent continuity and personally relevant outcomes.

## Portfolio artifacts

| Artifact | Capability demonstrated |
| --- | --- |
| [Product case study](case-study/HomeyB_Case_Study.md) | Product thinking, trade-offs, investigation, and learning |
| [Product brief and PRD](artifacts/Product_Brief_and_PRD.md) | Problem, personas, scope, rules, and release criteria |
| [User stories and acceptance criteria](artifacts/User_Stories_and_Acceptance_Criteria.md) | Translating needs into testable behavior |
| [AS-IS / TO-BE process flows](artifacts/Process_Flows.md) | Process analysis and exception handling |
| [Requirements traceability matrix](artifacts/Requirements_Traceability_Matrix.csv) | Requirement-to-test traceability |
| [UAT plan and test cases](artifacts/UAT_Plan_and_Test_Cases.csv) | Business validation and quality planning |
| [Prioritization and roadmap](artifacts/Prioritization_and_Roadmap.md) | MVP choices and evidence-gated sequencing |
| [Metrics and experiment plan](artifacts/Metrics_and_Experiment_Plan.md) | North Star, funnel, guardrails, and validation |
| [Stakeholders, risks, and decisions](artifacts/Stakeholders_Risks_and_Decisions.md) | Stakeholder, risk, and trade-off analysis |
| [SQL analysis examples](artifacts/SQL_Portfolio_Examples.md) | Product funnel, reliability, and retention analysis |

## Example of evidence-based problem solving

A tester could publish a Highlight at home but received a location-verification failure at the office. I investigated the initial hypothesis that rapid navigation interrupted presence registration by tracing startup coordination, presence state, navigation, backend validation, and client error mapping.

The evidence did not support navigation as the primary cause. The stronger finding was diagnostic ambiguity: multiple backend denials were represented by one location message. The product response was to align location-dependent surfaces around one confirmed-location contract and improve error classification and recovery rather than add unproven database writes.

## Honest validation status

HomeyB is a functioning portfolio-stage prototype. Informal testing revealed real usability and synchronization issues, but the project has not completed a statistically meaningful beta or measured production retention, revenue, or product-market fit. Proposed metrics and outcomes are identified as targets, not achieved results.

## Parky at a glance

Parky is an offline-first Android parking-memory app designed around one explicit save, transparent GPS accuracy, optional human-readable clues, and compass-based return guidance. It requires no account, backend, analytics, advertising, or mandatory map SDK.

I independently took Parky from problem framing and JTBD through MVP definition, requirements, prioritisation, implementation, physical-device validation, and release preparation. Key decisions included explicit save over unreliable automatic detection, honest uncertainty over false precision, compass-first guidance over an embedded map, and local-only storage over cloud convenience.

[Read the Parky case study](portfolio/Parky_Case_Study.md) or [open the full Parky repository](https://github.com/Prathamesh-S/Parky).

## Next validation milestone

- Conduct 8–12 discovery interviews.
- Run five moderated first-use and first-post usability sessions.
- Pilot with 30–50 consenting adults in one bounded community for two weeks.
- Measure activation, useful-response rate, posting reliability, safety signals, cost, and seven-day retention.
- Deepen one use case only if the evidence supports it.

## Repository boundary

This repository intentionally contains no application source code, APK, secrets, signing material, Firebase configuration, precise user location, or production user data.
