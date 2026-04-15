# Parsing Engine

## Overview

The parsing engine is responsible for turning raw syllabus PDFs into **reviewable academic deadline candidates**.

In Phase 1, the parsing system is designed to be:
- local-first
- deterministic
- explainable
- conservative

Its job is **not** to perfectly understand every syllabus.

Its job is to find likely academic tasks, attach evidence, assign confidence, and hand those candidates to the review flow where the student can verify them.

---

## Parsing Philosophy

The parsing engine follows a few core rules:

### 1. Suggest, do not assume
The parser produces **candidates**, not final truth.

### 2. Show why something was extracted
Every candidate should carry enough evidence for the student to quickly understand why it was detected.

### 3. Prefer fewer, stronger results
It is better to surface a smaller set of believable candidates than a long noisy list that weakens trust.

### 4. Stay honest when the syllabus is messy
If the document structure is weak or the signals are ambiguous, the parser should lower confidence and rely on the review flow rather than pretending certainty.

---

## Phase 1 Pipeline

The parsing engine follows a staged pipeline:

Syllabus PDF  
→ PDF text extraction  
→ text normalization  
→ date detection  
→ academic signal detection  
→ candidate assembly  
→ confidence scoring  
→ ambiguity and warning flags  
→ review queue

---

## Step 1: PDF Text Extraction

The engine begins by extracting raw text from uploaded PDF syllabi using `pdf.js`.

### Goals
- read syllabus text page by page
- preserve useful text ordering
- retain enough source context to support later review
- capture positional or source-location metadata where possible

### Why it matters
The parser does not only need text for detection. It also needs enough source linkage to later show:
- the evidence snippet
- the matched date
- where the item came from in the document

This is important because visible proof is part of the product’s trust model.

---

## Step 2: Text Normalization

Raw PDF text is often inconsistent, noisy, or broken across lines.

The normalization step helps make downstream extraction more reliable.

### Typical normalization tasks
- trim repeated whitespace
- merge broken lines when appropriate
- standardize punctuation spacing
- preserve enough structure for nearby-term matching
- prepare text chunks for pattern scanning

### Important note
Normalization should improve extraction without destroying source traceability. The system should still be able to connect a candidate back to an understandable snippet from the original syllabus.

---

## Step 3: Date Detection

The parser scans the normalized text for likely date expressions.

### Examples of date patterns
- `January 12`
- `Jan 12`
- `12 January`
- `2026-01-12`
- `01/12`
- `01/12/2026`
- `Tuesday, January 12`

### Date handling responsibilities
- detect likely due-date strings
- normalize extracted dates into a standard format
- infer missing year values from semester context
- reject dates outside the semester window
- flag ambiguous dates when month/day interpretation is unclear

### Why semester context matters
A syllabus may list dates without years. The semester setup step gives the parser boundaries so it can assign likely years and ignore clearly invalid results.

---

## Step 4: Academic Signal Detection

Dates alone are not enough.

The parser also looks for nearby academic language that suggests the date is attached to something meaningful.

### Common signals
- assignment
- lab
- quiz
- midterm
- exam
- final
- project
- presentation
- due
- deadline
- submit
- discussion
- participation

### Detection logic
The engine checks whether academic keywords appear:
- near a detected date
- in the same line or chunk
- in a heading or schedule-like structure
- with patterns that imply assessment or deliverables

This helps distinguish:
- a real assignment deadline
from
- a holiday
- a lecture topic
- a policy date
- a reading schedule item that may not require action

---

## Step 5: Candidate Assembly

Once the parser finds meaningful signals, it assembles a structured **deadline candidate**.

Each candidate should represent one likely academic task.

### Candidate contents
- title
- type
- date
- optional time
- course association
- evidence snippet
- matched date text
- matched keywords
- source location metadata
- flags
- confidence score

### Important distinction
A candidate is a machine-generated suggestion that may still be wrong, incomplete, or ambiguous. It is intended for review, not blind acceptance.

---

## Step 6: Confidence Scoring

Each candidate receives a confidence score so the system can rank results and communicate uncertainty clearly.

### Confidence signals may include
- clarity of the date match
- strength of nearby academic keywords
- title quality
- closeness between date and task language
- whether the item fits semester boundaries
- whether multiple strong signals support the same item
- whether the surrounding text looks like a schedule or deadline section

### Lower-confidence conditions
- weak or generic title
- isolated date with little academic context
- multiple possible task interpretations
- unclear month/day format
- broken PDF extraction
- incomplete surrounding text

### Product principle
Confidence exists to support review quality, not to simulate certainty.

---

## Step 7: Flagging and Ambiguity Detection

In addition to confidence scoring, the parser can attach explicit flags when an item may need extra human attention.

### Example flags
- `low-confidence`
- `ambiguous-date`
- `conditional`
- `missing-title`
- `unclear-time`
- `outside-semester`
- `duplicate-like`
- `weak-evidence`

Flags help the review interface communicate:
- why a candidate may be risky
- what kind of issue exists
- which items should be checked more carefully

---

## Step 8: Review Queue Output

The final output of the parsing engine is a ranked list of deadline candidates.

This list is passed to the review interface, where the student can:
- approve
- edit
- reject

This handoff is the boundary between:
- automated suggestion
and
- user-approved truth

---

## Engine Design Principles

### Conservative extraction
The parser should avoid flooding the user with weak guesses.

### Explainable output
Each result should be understandable enough that a student can quickly verify it.

### Graceful failure
When the syllabus is too messy, the parser should still produce partial help without pretending to be more accurate than it is.

### Fast iteration
Because syllabi vary widely, the engine should be easy to tune and improve over time as more edge cases appear.

---

## Types of Items the Engine Tries to Detect

Phase 1 is mainly concerned with important academic deadlines such as:
- assignments
- labs
- quizzes
- midterms
- exams
- finals
- projects
- presentations
- submission deadlines

Possible future expansion may include:
- readings
- office hour schedules
- participation milestones
- recurring class events
- course policy reminders

These are secondary to the core “what is due and when” workflow.

---

## Failure Modes

The parser must be built with realistic failure modes in mind.

### Common problems
- inconsistent syllabus formatting
- dates listed in tables or images
- broken text ordering in PDFs
- vague labels like “see LMS”
- multiple events sharing the same date
- missing years
- policy dates mistaken for deadlines
- reading schedules mistaken for required submissions

The system should be designed to handle these honestly through:
- confidence reduction
- flags
- evidence display
- assisted manual correction

---

## Suggested Module Structure

Example structure:

- `frontend/lib/parser/pdfParser.ts` — raw PDF extraction
- `frontend/lib/extract/dateDetection.ts` — date pattern matching
- `frontend/lib/extract/signalDetection.ts` — academic keyword and context logic
- `frontend/lib/extract/candidateBuilder.ts` — candidate assembly
- `frontend/lib/extract/confidence.ts` — scoring logic
- `frontend/lib/extract/flags.ts` — ambiguity and warning flags
- `frontend/lib/extract/index.ts` — orchestration of the pipeline

You can simplify or rename these based on the real codebase.

---

## Core Parsing Output

The central output of the engine is the `DeadlineCandidate`.

Suggested fields:

- `title`
- `type`
- `courseId`
- `dateISO`
- `time24h`
- `confidence`
- `sourceSnippet`
- `sourceLocation`
- `matchedDateText`
- `matchedKeywords`
- `flags`
- `status`

This model exists so the parser can produce something the student can inspect and decide on quickly.

---

## Why the Parsing Engine Matters

The parsing engine is the first “magic” moment in the product, but it is not the final value.

Its role is to reduce setup friction and accelerate clarity.

The real product promise is only fulfilled when the parser’s suggestions become part of a trusted semester view that the student can rely on week after week.