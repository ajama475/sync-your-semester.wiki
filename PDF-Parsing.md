# PDF Parsing

File: `frontend/lib/parser/pdfParser.ts`

## How It Works
- Uses `pdfjs-dist` legacy build for browser compatibility
- Reads the PDF as ArrayBuffer
- Loops through pages
- Concatenates text content into one raw string

## Output
Returns:
- `text` — extracted full text
- `metadata.pages` — total page count

## Known Limitations
- Scanned/image PDFs: pdf text extraction may return empty or garbage text
- Multi-column layouts: may create noisy reading order
- Tables: may flatten into merged lines (handled partially by chunk splitting)