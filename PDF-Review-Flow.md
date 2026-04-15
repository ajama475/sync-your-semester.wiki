# PDF Review Flow

## Overview

The PDF Review Flow is the trust layer of **Sync Your Semester**.

It is the part of the product where machine-suggested deadline candidates become user-verified academic tasks.

The parser may find likely assignments, labs, quizzes, exams, or project deadlines, but the review flow is what makes the system believable. It gives students a fast way to check what was extracted, see where it came from, and decide what should actually enter their semester record.

---

## Why This Flow Matters

The product does not ask students to blindly trust parsing.

Instead, it is built around a simple contract:

> the app helps you move faster, but you stay in control of what becomes part of your semester.

This matters because syllabi are inconsistent:
- formatting varies widely
- dates may be ambiguous
- PDFs may extract text poorly
- not every detected item is truly actionable

A good review flow protects trust while still saving time.

---

## Core Goal

The goal of the PDF Review Flow is to let a student answer four questions quickly:

- What did the system find?
- Why did it find this?
- Can I trust it?
- What should I do with it?

If those questions are answered clearly, the student can move through review with confidence instead of friction.

---

## Position in the Product Flow

The review flow sits between parsing and planning:

Syllabus Upload  
→ Parsing Engine  
→ **PDF Review Flow**  
→ Verified Task Ledger  
→ Horizon View

This makes it the bridge between:
- automated extraction
and
- trusted semester organization

---

## Core Interaction Model

The review flow uses a split-screen structure:

### Left Side: PDF Viewer
Shows the original syllabus so the student can inspect the source directly.

### Right Side: Review Queue
Shows extracted deadline candidates in a structured list.

When a student selects a candidate on the right, the corresponding source area in the PDF should be highlighted on the left.

This creates the key trust moment:
- the app suggests something
- the student sees the evidence
- the student decides whether it is correct

---

## Review Card Contents

Each candidate in the review queue should show enough information to support a quick decision.

### Recommended fields
- task title
- task type
- course name
- due date
- optional time
- confidence score
- source snippet
- warning flags
- review status

### Why these fields matter
The student should not need to open a deep edit screen just to understand what the candidate is. The list itself should be readable enough to support fast scanning.

---

## Candidate States

A candidate can move through several states during review.

### `pending`
The item has been extracted but not yet reviewed.

### `approved`
The student accepts the item as correct and adds it to the verified semester record.

### `edited`
The student accepts the item after changing one or more fields.

### `rejected`
The student decides the item is incorrect or not worth including.

These states help maintain a clean separation between:
- machine suggestions
and
- user-confirmed truth

---

## Main Review Actions

### 1. Approve
Use when the extracted item looks correct as shown.

**Effect:**
- moves the item into the verified task ledger
- marks it as approved

### 2. Edit
Use when the extraction is close but needs correction.

Common edits:
- fix title
- fix type
- fix date
- add or remove time
- adjust ambiguous information

**Effect:**
- preserves the parsing assist
- lets the student correct mistakes without retyping from scratch

### 3. Reject
Use when the candidate is not actually a meaningful academic task.

Examples:
- a policy date
- a lecture topic date
- a false positive from noisy PDF text
- a duplicate-like candidate

**Effect:**
- removes the item from the set of pending review tasks
- helps reduce noise in the final ledger

---

## Source Proof and Highlighting

Source proof is one of the most important parts of the review flow.

Each candidate should be traceable back to:
- the matched date text
- surrounding source snippet
- the page or approximate source location in the PDF

### Ideal interaction
- the student selects a review card
- the PDF viewer jumps to the relevant page
- the related region is highlighted
- the student can compare the extracted fields against the original text immediately

This is what turns the experience from “AI guessed something” into “I can see exactly where this came from.”

---

## Confidence and Warning Signals

The review flow should communicate uncertainty clearly without becoming noisy.

### Confidence score
The score helps rank items and gives the student a quick sense of extraction strength.

### Warning flags
Flags explain why an item may need extra attention.

Examples:
- `low-confidence`
- `ambiguous-date`
- `missing-title`
- `unclear-time`
- `weak-evidence`
- `duplicate-like`

### UX principle
Confidence should support judgment, not replace it.

Students should never feel pressured to trust an item just because the number is high.

---

## Review Ordering

The review queue should help the student move efficiently.

### Good default ordering
- strongest candidates first
- low-confidence items later
- optionally grouped by course

This creates momentum:
- easy approvals happen first
- uncertain items are handled after the student understands the system

A review flow that begins with obvious false positives weakens trust early.

---

## Assisted Manual Mode

When the parser performs poorly, the product should shift gracefully into assisted manual review.

### When to trigger it
- many low-confidence candidates
- repeated ambiguity flags
- weak evidence across the document
- very sparse extraction from an obviously important syllabus

### Behavior
- show a clear message that the syllabus was difficult to parse
- reduce the sense of false automation
- offer manual entry with the PDF still visible for reference

### Principle
When confidence is low, the system should become more helpful and more honest, not more assertive.

---

## Editing Experience

The edit view should be lightweight and focused.

### Editable fields
- title
- type
- date
- optional time
- notes, if supported

### Non-editable or evidence-linked fields
- source snippet
- matched date text
- confidence
- flags

The review interface should make it easy to correct the result while still preserving the evidence that led to it.

---

## Handling Duplicates and Near-Duplicates

The review flow should be prepared for cases where the parser creates overlapping items.

Examples:
- “Assignment 1 due Jan 20”
- “A1 submission deadline Jan 20”

These may refer to the same real task.

### Recommended handling
- mark possible duplicate candidates
- allow the student to reject one quickly
- avoid forcing both into the verified ledger

Duplicate handling matters because repeated noise makes the system feel less trustworthy.

---

## Empty and Weak Parse States

The review flow should also handle cases where the parser finds very little.

### Example scenarios
- image-heavy syllabus
- scanned PDF with weak text extraction
- unusual formatting
- sparse or poorly structured deadline section

### Good response
- explain that extraction was limited
- avoid pretending the document had no important dates
- offer manual entry with the PDF open as support

This protects the student from a false sense of completeness.

---

## Success Criteria for the Flow

A strong review flow should make the student feel:

- the system found useful starting points
- I can check everything that matters
- I do not need to retype my entire syllabus
- I still control what becomes real

That balance is the whole point.

---

## Suggested UI Components

Example component structure:

- `PDFViewer` — renders the uploaded syllabus
- `ReviewQueue` — lists extracted candidates
- `ReviewCard` — displays one candidate
- `Inspector` — shows detailed fields and edit controls
- `EvidenceSnippet` — shows matched source text
- `ReviewToolbar` — filtering, progress, or navigation controls

Use this as a conceptual structure even if the exact file names differ.

---

## Suggested Data Inputs

The PDF Review Flow depends on a structured candidate format such as:

- `title`
- `type`
- `courseId`
- `courseName`
- `dateISO`
- `time24h`
- `confidence`
- `sourceSnippet`
- `sourceLocation`
- `matchedDateText`
- `matchedKeywords`
- `flags`
- `status`

It also needs PDF metadata or source mapping data to support scroll-to-source and highlighting behavior.

---

## Why This Flow Is Central

The parsing engine may be the hook, but the review flow is what makes the product trustworthy.

Without review, the system feels risky.  
With review, the system becomes believable.

That is why the PDF Review Flow is not just a supporting screen. It is one of the central product surfaces in Sync Your Semester.