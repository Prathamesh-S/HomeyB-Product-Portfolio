# Stakeholders, Risks, and Decision Log

## Stakeholder map

| Stakeholder | Need | Influence | Engagement |
| --- | --- | --- | --- |
| Local seeker | Fast trustworthy answer | High | Interviews, usability, beta feedback |
| Contributor | Easy safe contribution | High | Observe publishing/reply journey |
| Community moderator | Actionable reports | High | Define workflow and service levels |
| Product/operations | Useful and sustainable usage | High | KPI and cost dashboard |
| Engineering | Testable bounded requirements | High | Acceptance criteria and decision records |
| Privacy/legal | Proportionate location processing | High | Review data, consent, retention, deletion |

## Risk register

| Risk | Likelihood | Impact | Mitigation | Early signal |
| --- | --- | --- | --- | --- |
| Empty local network | High | High | Bounded pilot, useful empty state | sessions with zero candidates |
| Location discomfort | Medium | High | foreground only, coarse location, clear explanation | permission denial |
| Harassment/spam | Medium | High | consent, blocks, reports, cooldowns | reports/1,000 interactions |
| Incorrect local info | Medium | High | expiry, helpfulness, non-authoritative framing | disputes/reports |
| Generic publishing failures | Medium | Medium | error taxonomy, observability, draft preservation | failure rate by reason |
| Realtime database cost | Medium | High | bounded queries, backoff, quotas, phased caching | cost/DAU |
| Premature expansion | Medium | High | one-context validation gate | weak retention by geography |

## Selected decisions

| Decision | Why | Trade-off |
| --- | --- | --- |
| Coarse H3 location | useful proximity with less tracking exposure | less precise distance |
| Foreground presence | privacy and battery boundary | activity becomes stale after exit |
| Shared confirmed location | consistent discovery and publishing | actions may wait briefly for confirmation |
| Consent before chat | prevents unsolicited private access | extra step in conversion |
| Type-specific expiry | matches information value | added policy complexity |
| Dating excluded | avoids incompatible safety scope | smaller initial market |
| Observe before extra writes | protects cost and diagnosis quality | requires better telemetry |

