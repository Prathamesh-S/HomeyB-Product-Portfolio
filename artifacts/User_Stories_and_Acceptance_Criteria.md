# User Stories and Acceptance Criteria

## Epic 1 — Location onboarding

**Story:** As a new user, I want to understand why location is needed before granting access so I can make an informed choice.

**Acceptance criteria**

- Explanation precedes the operating-system prompt.
- It explains nearby value and states that exact coordinates are not displayed.
- Denial provides a recovery route.
- Background location is not requested.

## Epic 2 — Nearby discovery

**Story:** As a user, I want to see relevant active people within my chosen radius so I can decide whom to approach.

**Acceptance criteria**

- Only fresh, visible presence is eligible.
- Radius presets are selectable.
- Spatial candidates receive a final distance check.
- UI shows approximate distance/activity, not coordinates.
- Blocks are excluded in both directions.
- Empty results provide a useful safe next action.

## Epic 3 — Highlights

**Story:** As a user, I want to publish a Question, Update, Recommendation, or Lost & Found post for my current area.

**Acceptance criteria**

- Publishing uses the same confirmed location as discovery.
- Empty or over-limit content is rejected.
- Type-specific expiry is applied.
- Failed publishing does not discard the draft.
- Recoverable location, cooldown, validation, and service failures have distinct guidance.

## Epic 4 — Connections

**Story:** As a user, I want to continue a useful conversation privately only after mutual agreement.

**Acceptance criteria**

- Recipient can accept or decline.
- Private chat is created only after acceptance.
- Only participants can access it.
- Removing a connection or blocking prevents further communication.

## Epic 5 — Activity

**Story:** As a user, I want personally relevant replies and connection outcomes without retaining an old local feed.

**Acceptance criteria**

- Events are visible only to their recipient.
- Old-area general content is not exposed.
- Events can be marked read and expire according to policy.

