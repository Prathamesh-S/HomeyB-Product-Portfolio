# HomeyB — Product Brief and Lean PRD

## Vision

Create a safe, temporary local network that helps people obtain useful nearby context or begin a relevant interaction without exposing exact location.

## Problem

Broad feeds, permanent communities, and known-contact networks are inefficient for immediate needs that depend on people currently in the same area.

## Personas

- Local seeker: needs timely information about a place, queue, route, service, or event.
- Activity seeker: wants nearby people for sports, study, work, or friendship.
- Local contributor: can answer questions or share useful recommendations.

## Goals

- Deliver local value within minutes.
- Support both temporary and structured content.
- Preserve useful relationships only through mutual consent.
- Reduce location exposure and old-area access.
- Measure activation, usefulness, trust, reliability, and cost.

## Non-goals

Emergency response, exact maps, movement trails, background tracking, dating, permanent local groups, voice/video, and fully automated moderation.

## MVP scope

**Must:** Authentication, 18+ profile, foreground location, approximate presence, radius selection, Nearby, Buzz, Hives, Highlights, Connections, private chat, Activity, blocking, reporting, and rate limits.

**Should:** Better error taxonomy, telemetry, moderation workflow, reliable account deletion, scheduled cleanup, beta feedback.

**Later:** Community pilots, quality signals, notification optimization, and expansion after evidence of retention.

## Functional rules

- Fresh confirmed presence is required for local publishing.
- Public location is coarse, and exact coordinates are never displayed.
- Nearby candidates receive a final exact-distance check.
- Content expires according to its purpose.
- Movement removes general access to the previous area.
- Private chat requires acceptance.
- Blocking works in both directions.
- Risky actions are rate-limited by trusted rules.

## Release criteria

- First-use, posting, connection, and blocking flows pass.
- Public data exposes no exact location.
- Key activation and failure events are measurable.
- Crash reporting, legal pages, and account deletion are accessible.
- Known limitations are disclosed to beta testers.

