# Architecture

## Phase 1 Architecture

**Sync Your Semester** is designed as a local-first web app. In Phase 1, the core workflow runs in the browser so students can upload syllabi, review extracted deadlines, and build a verified semester view without relying on external AI services for parsing.

### High-Level Flow

Syllabus PDF Upload  
→ PDF Text Extraction (`pdf.js`)  
→ Date and Task Detection  
→ Confidence Scoring  
→ Candidate Review Queue  
→ Human Verification (approve / edit / reject)  
→ Verified Task Ledger  
→ Horizon View (`Today`, `This Week`, `Next Week`)

---

## Architectural Goal

The architecture is built around one core idea:

> extraction should help the student move faster, but trust should always come from reviewable proof.

The system is not designed to silently “understand” a syllabus and act on it without oversight. Instead, it is designed to surface likely academic deadlines, show where they came from, and let the student verify them quickly.

---

## Phase 1 Design Principles

- **Local-first by default**  
  Parsing and review should work entirely on the client in Phase 1.

- **Trust through visible proof**  
  Each extracted item should be tied to source text that the student can inspect.

- **Honest uncertainty**  
  Low-confidence results should be clearly marked instead of hidden behind false certainty.

- **Fast review over perfect automation**  
  The goal is not flawless extraction. The goal is a review flow that is fast, believable, and useful.

- **Academic specificity**  
  The architecture is shaped around syllabus structure, semester dates, and student planning needs rather than generic document parsing.

---

## Core Flow in More Detail

### 1. Semester Setup
Before parsing begins, the student defines the academic context:
- semester start date
- semester end date
- course name
- optional course code

This context is used to:
- assign missing years to extracted dates
- reject dates outside the semester range
- connect each syllabus to the correct course

### 2. PDF Ingestion
The user uploads one or more syllabus PDFs. Each uploaded file is associated with a course.

### 3. PDF Text Extraction
The app uses `pdf.js` to extract text content from the PDF and, where possible, preserve positional information that can later support source highlighting in the review interface.

### 4. Candidate Detection
The extraction pipeline scans the syllabus text for likely academic items such as:
- assignments
- labs
- quizzes
- midterms
- exams
- projects
- presentations
- deadlines

This stage combines date detection with nearby academic keywords and structural cues from the document.

### 5. Confidence Scoring
Each detected item is scored based on signals such as:
- strength of the detected date
- proximity between date and academic keyword
- title quality
- evidence clarity
- ambiguity flags
- whether the item fits the semester window

The result is a ranked list of candidates, with stronger items shown first.

### 6. Review and Verification
Candidates are shown in a review interface where the student can:
- approve the item
- edit incorrect fields
- reject false positives

Each candidate should include:
- extracted title
- date
- course
- confidence score
- source snippet
- relevant flags

This review step is the trust layer of the product.

### 7. Verified Task Ledger
Approved items become part of the master academic task list, which acts as the source of truth for the semester.

### 8. Horizon View
Verified tasks are organized into a student-friendly planning view such as:
- Today
- This Week
- Next Week
- This Month

This is the main ongoing use case after setup and review are complete.

---

## Key Modules

- **UI orchestration**  
  Handles upload flow, review flow, and dashboard interactions

- **Semester context layer**  
  Stores term boundaries and course metadata used during extraction

- **PDF parsing layer**  
  Extracts raw text and positional information from uploaded syllabi

- **Detection and extraction layer**  
  Identifies likely academic tasks and due dates from document content

- **Confidence and flagging layer**  
  Scores candidates and marks ambiguity, uncertainty, or incomplete extraction

- **Review layer**  
  Presents candidate items for approve / edit / reject decisions

- **Task ledger layer**  
  Stores approved academic items as the verified semester record

- **Planning view layer**  
  Organizes approved tasks by urgency and time horizon

---

## Current File / Module Map

You can adapt this to your actual codebase as it evolves:

- `frontend/app/components/` — upload, review, and dashboard UI
- `frontend/lib/parser/` — PDF extraction and document processing
- `frontend/lib/extract/` — deadline detection, scoring, and candidate generation
- `frontend/lib/review/` — review queue shaping and candidate actions
- `frontend/lib/tasks/` — verified task storage and ledger logic
- `frontend/lib/date/` — semester-aware date interpretation and normalization

If you still want to mention current concrete files, keep them accurate and minimal. For example:

- `frontend/app/components/PanicUpload.tsx` → likely should be renamed as the product naming matures
- `frontend/lib/parser/pdfParser.ts`
- `frontend/lib/extract/*`

---

## Core Data Model

The core unit in the extraction pipeline is the **deadline candidate**.

### `DeadlineCandidate`

Suggested fields:

- `title`
- `type`
- `courseId`
- `dateISO`
- `time24h` (optional)
- `confidence`
- `sourceSnippet`
- `sourceLocation`
- `matchedDateText`
- `matchedKeywords`
- `flags`
- `status` (`pending`, `approved`, `edited`, `rejected`)

### Purpose of the model

This object represents a **possible academic task**, not a guaranteed truth.

That distinction matters.

A `DeadlineCandidate` exists so the system can say:

> “Here is something that looks important, here is why we think so, and here is the source. You decide whether it belongs in your semester record.”

---

## Verified Task Model

Once approved, a candidate becomes a verified task in the semester ledger.

Suggested verified fields:

- `id`
- `title`
- `type`
- `courseId`
- `courseName`
- `dateISO`
- `time24h` (optional)
- `urgency`
- `status`
- `notes`
- `sourceMetadata`

This separation keeps the architecture clean:
- **candidate** = machine-suggested
- **verified task** = user-approved truth

---

## Why This Architecture Matters

This architecture supports the product’s most important promise:

> students should not have to manually rebuild their semester from scratch, but they also should not be asked to trust automation blindly.

That is the balance the system is built to preserve.