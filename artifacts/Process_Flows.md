# AS-IS / TO-BE and Process Flows

## User problem: obtaining local context

### AS-IS

```text
Local need arises
  → Search broad social feed / map / closed group
  → Find outdated or non-local information
  → Ask a broad audience or abandon
  → Value is slow or uncertain
```

### TO-BE with HomeyB

```text
Open app
  → Understand and grant foreground location
  → Confirm approximate current-area presence
  → View Nearby / Hive / Highlight context
  → Ask or contribute
  → Receive useful local response
  → Optionally connect by mutual consent
```

## Highlight publishing flow

```text
Open composer
  → Select type
  → Write draft
  → Validate content
  → Confirm current location lease
      ├─ Fresh: submit
      └─ Stale/moved: refresh location, preserve draft, then submit
  → Backend validates identity, location, fields, cooldown, and policy
      ├─ Pass: publish and show success
      └─ Fail: classify error and provide relevant recovery
```

## Movement flow

```text
Meaningful movement detected
  → Coordinate one presence update
  → Confirm new coarse area
  → Refresh Nearby
  → Rebind Hives/Buzz/Highlights to new area
  → Remove general access to old-area content
  → Preserve only personally relevant Activity
```

## Exception flows

- Permission denied: explain limitations and link to settings.
- GPS unavailable: keep draft, request recovery, do not publish with stale area.
- Network unavailable: show cached safe data where appropriate and retry explicitly.
- Cooldown active: show remaining or general wait guidance, not a location error.
- User blocked/banned: trusted backend prevents discovery or publishing.

