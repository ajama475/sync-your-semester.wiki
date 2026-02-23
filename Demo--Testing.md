# Demo & Testing

## Demo PDFs
Location: `frontend/public/demo/`

Common test files:
- `syllabus-clean.pdf` — “golden path” for first-run confidence
- (optional) messy/scanned variants for edge cases

## Manual Test Checklist
1. Upload a clean syllabus PDF
2. Confirm page count appears
3. Confirm candidates appear in DeadlineList
4. Select a candidate → Inspector opens
5. Edit title/date/time → changes persist
6. Add “Manual Entry” → appears in list and exports
7. Export `.ics` → import into a calendar client and confirm events

## Expected Failure Modes
- Scanned PDF: low/no extracted text
- Tables/multi-column: noisy extraction, lower confidence
- Ambiguous slash dates: flagged + reduced confidence