# HomeyB Product Case Study

## Executive summary

People often need information tied to their immediate surroundings—whether a facility is open, why a delay is occurring, where to find a service, or who nearby shares an activity. Existing social platforms optimize for established relationships, broad feeds, or pre-existing groups.

HomeyB explores a temporary, privacy-aware social layer centered on a user’s approximate current location. I took the idea from problem framing to a functioning Android prototype and documented the product, business, safety, measurement, and delivery decisions behind it.

## My role

Co-Founder & Product Lead: problem framing, MVP definition, user journeys, requirements, prioritization, interaction decisions, privacy and safety rules, solution analysis, technical execution, issue investigation, analytics design, and release coordination. My co-founder contributed feature input, physical-device testing, defect feedback, release validation, and Play Console coordination.

## Problem statement

When entering an unfamiliar or changing place, a person lacks a fast and privacy-conscious way to:

- discover currently active people nearby;
- ask people with immediate local context;
- separate timely updates from longer-lived recommendations;
- continue a useful interaction without revealing exact location.

## Target users and job

Initial contexts include campuses, commuting, local activities, and people new to an area.

> When I need context or connection in my present area, help me reach relevant nearby people quickly without revealing my exact location.

## Hypothesis

If users can access a temporary approximate-location network with clear topic and consent boundaries, they will obtain useful local responses faster than through broad feeds or closed groups.

This is a hypothesis; structured interviews and a meaningful beta have not yet validated it.

## MVP

1. Nearby — active users within a selected radius.
2. Live Buzz — short-lived local conversation.
3. Interest Hives — controlled contexts such as sports, study/work, friends, and local help.
4. Local Highlights — Questions, Updates, Recommendations, and Lost & Found with suitable lifetimes.
5. Connections and Activity — mutual-consent private continuity and personally relevant outcomes.

## Key decisions

- Use approximate H3 location rather than displaying exact coordinates.
- Use foreground presence rather than background tracking.
- Separate temporary conversation from more durable local knowledge.
- Remove general access to an old area after movement.
- Require mutual connection before private chat.
- Exclude dating from the MVP because it needs a different safety model.

## Evidence-based investigation

A tester could post at home but received “Could not verify this nearby post” at the office. The first hypothesis was that quickly navigating away from Nearby interrupted presence registration.

I traced startup coordination, presence confirmation, navigation behavior, posting rules, and client error mapping. Navigation did not cancel the presence write. The more important finding was that multiple backend denials were represented by one location error, creating diagnostic ambiguity.

The resulting decision was to align all location-dependent surfaces around a shared confirmed-location state, preserve drafts and recovery behavior, and improve error classification/observability before adding database writes without evidence.

This demonstrates hypothesis testing: observation → hypothesis → evidence → conclusion → product decision.

## Cost and scale decision

Realtime discovery can become expensive when every user repeatedly runs the same geographic query. I documented a phased future architecture using durable location leases, connection presence, adaptive H3 planning, shared hot-area views, event-driven invalidation, quotas, and rollback controls. The proposal remains a roadmap, not a claimed production outcome.

## Measurement

Proposed North Star: weekly users who complete a useful local interaction.

Supporting measures:

- permission and first-value activation;
- time to first useful response;
- Highlight publish success;
- useful response and helpfulness;
- seven-day retention;
- safety reports and blocks;
- discovery requests and database operations per active user.

## Outcome

The result is a functioning portfolio-stage Android product with a coherent MVP, explicit business rules, privacy-aware spatial model, testable requirements, measurement plan, deployment evidence, and phased roadmap.

## Limits and next step

The prototype does not claim product-market fit, paying customers, or measured retention. The next responsible step is 8–12 discovery interviews, five usability sessions, and a two-week 30–50 person closed beta in one bounded environment.
