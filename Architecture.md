# Architecture

## Phase 1 Architecture (Local-Only)
PanicButton runs in-browser:

PDF Upload
→ PDF Text Extraction (pdfjs)
→ Date Detection (regex patterns)
→ Deadline Scoring (keywords + proximity + flags)
→ Candidate List (table view)
→ Inspector (human verification)
→ Export to .ics

## Design Principles
- Built for panic: minimal steps, fast clarity
- Explainability: each candidate shows evidence
- Honest uncertainty: confidence scores + low-confidence flags
- No cloud: parsing happens client-side

## Key Modules
- UI orchestration: `frontend/app/components/PanicUpload.tsx`
- PDF parser: `frontend/lib/parser/pdfParser.ts`
- Extraction: `frontend/lib/extract/*`
- Calendar export: `frontend/lib/calendar/ics.ts`

## Data Model
`DeadlineCandidate` is the core unit:

- `title`, `type`, `dateISO`, optional `time24h`
- `confidence` (0–100)
- `evidence` (snippet, matched date, keywords)
- `flags` (ambiguity, low-confidence, conditional, etc.)