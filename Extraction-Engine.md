# Extraction Engine

Location: `frontend/lib/extract/`

## Overview
The extraction engine is deterministic and explainable:
1. Find date matches in raw text
2. Extract contextual line around each date
3. Split into assessment chunks
4. Score with keywords + proximity signals
5. Emit candidates above a minimum threshold
6. Deduplicate and sort

## Files
- `models.ts` — types (DeadlineCandidate, Evidence, ExtractionResult)
- `datePatterns.ts` — date regex + normalization to YYYY-MM-DD
- `scoring.ts` — keyword detection and confidence scoring
- `extractor.ts` — main pipeline that constructs candidates

## Confidence Model (High Level)
Scoring combines:
- deadline signals ("due", "submit", "deadline", etc.)
- type keywords proximity (assignment, midterm, quiz…)
- penalties for ambiguity (slash dates) and missing clarity
- flags for low confidence

## Output Guarantees
Each emitted candidate includes:
- normalized date (`dateISO`)
- confidence score
- evidence snippet and matched date text
- matched keywords for explainability