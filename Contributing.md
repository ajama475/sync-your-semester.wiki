# Contributing

## Philosophy
- Explainability > automation
- Small diffs > refactors
- Deterministic logic > black-box behavior (Phase 1)

## Where to Work
- UI improvements: `frontend/app/components/`
- Parsing improvements: `frontend/lib/parser/`
- Extraction accuracy: `frontend/lib/extract/`
- Calendar export: `frontend/lib/calendar/`

## Contribution Guidelines
- Avoid renaming core model fields (`DeadlineCandidate`, `Evidence`)
- Keep extraction changes deterministic and testable
- If you add new flags, ensure they surface in Inspector or evidence
- Prefer adding tests/checklists to the wiki or docs for changes