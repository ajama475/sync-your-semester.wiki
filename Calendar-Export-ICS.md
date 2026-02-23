# Calendar Export (ICS)

File: `frontend/lib/calendar/ics.ts`

## What It Does
Converts verified `DeadlineCandidate[]` into an `.ics` calendar file.

## Rules
- Skips invalid ISO dates
- Skips negative-confidence candidates
- If `time24h` exists and is valid:
  - Creates timed event (1 hour default duration)
- Otherwise:
  - Creates all-day event

## Metadata Included
Event description includes:
- type
- confidence
- flags
- time (if present)
- matched date text
- matched keywords
- evidence snippet