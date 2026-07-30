# Prioritization and Roadmap

## Method

Use MoSCoW for MVP scope and RICE-style scoring for competing enhancements. Scores are decision aids, not false precision; assumptions must be stated.

## MVP rationale

**Must have:** authentication, location consent, coarse presence, Nearby, local content, consent-based connections, Activity, blocking/reporting, and server rules. Without these, the core local-value or trust loop is incomplete.

**Should have:** clearer errors, deeper telemetry, moderation operations, cleanup, deletion workflow, and beta feedback. These are required before public scale but do not all prove the initial user journey.

**Could have:** quality signals, optimized notifications, partnerships, and advanced cost architecture after demand is measured.

**Won’t have now:** exact maps, background tracking, dating, creator feeds, calls, and expansion into many locations.

## Now / Next / Later

### Now — prove correctness and usability

- Verify first-use and publishing reliability.
- Separate location, validation, cooldown, and service errors.
- Run discovery interviews and usability tests.
- Establish instrumentation and cost guardrails.

### Next — prove local usefulness

- Pilot one bounded community.
- Improve time to first useful response.
- Build lightweight moderator and feedback workflows.
- Measure cohort retention and safety signals.

### Later — scale only proven behavior

- Introduce adaptive H3 and shared discovery views under feature flags.
- Optimize notification relevance.
- Expand geographically only after one use case retains users.

## Decision rule

Prioritize changes that increase useful local interactions or reduce trust/reliability risk. Do not optimize for feature count.

