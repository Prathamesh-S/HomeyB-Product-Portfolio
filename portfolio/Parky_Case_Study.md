# Parky Product Case Study

## Executive summary

Drivers often remember the general area where they parked but lose the final distance or contextual detail—floor, zone, pillar, row—that GPS cannot capture reliably. I designed and built Parky as a focused, privacy-first alternative: one explicit save, honest GPS accuracy, optional clues, and offline return guidance.

**Role:** Independent Product Builder  
**Status:** Working Android product installed and validated on a physical device  
**Stack:** React Native, Expo, TypeScript, SQLite, Android native integrations

## User job

> When I leave my vehicle somewhere difficult to remember, help me capture enough location and context in a few seconds so I can confidently return later.

The product treats parking recall as both a navigation problem and a memory-reconstruction problem: GPS provides an approximate point, while a floor, zone, bay, note, or private photograph provides context that GPS cannot know.

## Solution delivered

- Fresh high-accuracy GPS sampling for up to six seconds, retaining the best reported fix.
- Visible accuracy and a weak-signal warning rather than false precision.
- Optional floor, zone, bay, note, and private photograph.
- Offline straight-line distance, direction, and compass guidance.
- Optional hand-off to an installed maps application.
- Up to 50 locally stored parking records with no account or backend.
- Quick Settings tile, Home Screen widget, and launcher shortcuts to reduce capture friction.

## Product decisions and trade-offs

### Explicit save over automatic detection

Automatic detection can be convenient but may save the wrong location, require background access, depend on vehicle Bluetooth, or increase privacy and battery costs. Parky uses deliberate saving and makes that action faster through Android entry points.

### Honest uncertainty over false precision

A map pin may look exact even when its uncertainty covers several parking rows. Parky exposes the operating system's accuracy estimate and recommends a clue when the GPS fix is weak.

### Compass-first over an embedded map

Offline bearing and distance avoid a map SDK, API key, recurring infrastructure, and network dependency. The trade-off is that straight-line guidance cannot understand walls, roads, restricted paths, or floors.

### Local-only over cloud synchronisation

SQLite and private app storage support the privacy proposition and eliminate account friction and backend cost. The deliberate trade-off is no cross-device restoration after uninstall or device loss.

## BA and product artefacts

The [full Parky repository](https://github.com/Prathamesh-S/Parky) includes:

- product case study and competitive analysis;
- BRD and PRD;
- user stories and Given/When/Then acceptance criteria;
- process models, business rules, traceability, CRUD, RACI, and risk analysis;
- prioritisation, roadmap, KPI framework, and experiment plan;
- evidence register separating verified delivery from future hypotheses.

## Delivery evidence

- Standalone Android APK built and installed on a Samsung physical device.
- TypeScript validation passed.
- Expo Doctor passed 19 of 20 checks; remaining patch-level dependency drift is documented.
- Android Quick Settings tile, widget, and launcher entry points implemented.

## Validation boundary

Parky has no claimed production users, retention, revenue, or completed formal research. The next responsible validation step is problem interviews, task-based usability sessions, consented funnel measurement, low-signal testing, accessibility review, and Play internal testing.

## Capabilities demonstrated

**Product:** problem framing, JTBD, MVP scoping, prioritisation, product trade-offs, privacy positioning, metrics design, validation planning, and roadmap ownership.

**Business analysis:** requirements definition, process decomposition, acceptance criteria, business rules, traceability, exception handling, stakeholder analysis, and risk management.

**Technical delivery:** React Native/TypeScript implementation, SQLite persistence, geospatial logic, Android integrations, physical-device validation, and release preparation.
