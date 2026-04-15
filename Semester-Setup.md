# Semester Setup

## Overview

Semester Setup is the first structured step in **Sync Your Semester**.

Its purpose is to give the app the academic context it needs before parsing begins. This includes the semester timeline and the list of courses the student wants to organize.

Without this setup step, the parser would have less context for interpreting dates correctly, associating syllabi with the right course, and filtering out irrelevant results.

Semester Setup is not just a form. It is the anchor that makes the rest of the workflow more accurate and more trustworthy.

---

## Why Semester Setup Matters

Many syllabi do not include complete, well-structured date information.

Common problems include:
- dates without years
- inconsistent date formats
- multiple courses with separate syllabi
- deadlines that fall outside the actual semester window
- ambiguous academic context when files are uploaded without course information

The setup step helps solve these problems early.

### What it gives the system
- semester start date
- semester end date
- course identity
- optional course code
- a clean file-to-course mapping

### What it gives the student
- a clearer starting point
- a more structured upload flow
- fewer parsing mistakes later
- a stronger sense that the app understands the semester context

---

## Main Goals

Semester Setup should do four things well:

### 1. Define the semester boundary
The app needs a start date and end date so it can interpret and validate extracted dates.

### 2. Establish the course list
Each syllabus should belong to a known course rather than existing as an unnamed PDF.

### 3. Reduce downstream ambiguity
The more context the parser has, the better it can infer missing year values and reject impossible dates.

### 4. Keep the student oriented
The first screen should feel calm, useful, and practical rather than overbuilt or ceremonial.

---

## Position in the Product Flow

Semester Setup comes before upload and parsing:

Semester Setup  
→ Syllabus Upload  
→ Parsing Engine  
→ PDF Review Flow  
→ Verified Task Ledger  
→ Horizon View

This is why it acts as the foundation of the rest of the product.

---

## What the Student Enters

### Semester Dates
The student sets:
- semester start date
- semester end date

These dates are used to:
- infer missing years from extracted deadlines
- filter out dates that clearly fall outside the term
- support urgency views later in the dashboard

### Course Information
For each course, the student can add:
- course name
- optional course code

Examples:
- `CMPUT 301` — Introduction to Software Engineering
- `ECON 281` — Intermediate Microeconomics

### File Association
Each uploaded syllabus should be linked to one course. This prevents confusion during parsing and review.

---

## Why Course Setup Matters

The course list is not only useful for display. It helps structure the entire system.

### Benefits
- connects each PDF to a known course
- improves review readability
- supports the unified semester ledger
- allows grouping in the dashboard and horizon view
- avoids “mystery file” behavior after upload

A deadline without a course label is far less useful than one that already belongs to the right academic context.

---

## UX Principles

Semester Setup should feel:

- calm
- direct
- student-facing
- structured
- low-friction

It should not feel:
- ceremonial
- overly branded
- academic in a fake or editorial way
- like a complicated project management tool

The best tone is practical:
- “Set your semester dates”
- “Add your courses”
- “Upload syllabi”

Not:
- “Initialize your scholarly workspace”
- “Create your academic environment”

---

## Recommended Layout

A good Semester Setup page usually includes:

### Top Section
A simple header that explains the purpose of the step.

Example:
- **Set up your semester**
- Add your term dates and courses so Sync Your Semester can organize your deadlines correctly.

### Date Section
Two date fields:
- start date
- end date

### Course Section
A list of editable course rows with:
- course code
- course name
- remove button

### Action Area
A clear next step button such as:
- Continue
- Save and upload syllabi
- Next: Upload syllabi

The page should feel like a practical academic intake screen, not a marketing surface.

---

## Validation Rules

Semester Setup should include lightweight validation so the rest of the workflow has reliable inputs.

### Semester date validation
- start date must exist
- end date must exist
- end date must be after start date

### Course validation
- at least one course should exist before continuing
- course name should usually be required
- course code can remain optional

### File mapping validation
Once syllabi are uploaded, the UI should make it clear if any file has not been linked to a course.

The goal is not strict formality. The goal is to prevent confusion later.

---

## Parser Dependency

Semester Setup directly improves parsing quality.

### Examples of how it helps

#### Missing year inference
A syllabus might say:
- “Midterm: October 18”
- “Assignment 2 due November 3”

Without semester context, the year may be ambiguous. With semester dates, the system can infer the likely year more reliably.

#### Out-of-range filtering
If a PDF contains administrative dates or leftover text from an older course outline, the semester window helps reject results that do not belong in the active term.

#### Course assignment
When multiple syllabi are uploaded, the setup step ensures extracted deadlines enter review already tied to the correct course.

This makes the review flow cleaner and the final ledger more useful.

---

## Persistence

In Phase 1, Semester Setup data may be stored locally.

Typical persisted values:
- semester start date
- semester end date
- course list
- course identifiers
- file-to-course associations, if already made

Because the app is local-first in Phase 1, these values help preserve continuity without requiring a backend account system.

---

## Suggested Data Model

Example setup-oriented models:

### `SemesterContext`
- `semesterStartDate`
- `semesterEndDate`
- `courses`

### `Course`
- `id`
- `courseCode`
- `courseName`

### `UploadedSyllabus`
- `id`
- `fileName`
- `courseId`
- `status`

These can be adapted to the real codebase, but the conceptual structure should stay clear:
- one semester
- multiple courses
- one or more syllabi mapped into that structure

---

## Suggested UI Components

Example component breakdown:

- `SemesterSetupForm`
- `SemesterDateFields`
- `CourseList`
- `CourseRow`
- `AddCourseButton`
- `SetupActions`

Exact file names can vary, but the user-facing structure should remain simple and easy to scan.

---

## Common Failure Modes to Handle

Semester Setup should be resilient to ordinary student behavior.

### Common cases
- student only enters course code
- student only enters course name
- student adds duplicate or very similar course names
- student changes semester dates after uploading
- student uploads a syllabus before clearly naming the course

### Good behavior
- keep inputs editable
- avoid punishing small mistakes
- allow easy correction
- clearly reflect when changes may affect parsed results

The setup experience should reduce friction, not create it.

---

## Success Criteria

Semester Setup is successful when:
- the student can complete it quickly
- the app has enough context to parse responsibly
- uploaded syllabi are clearly tied to courses
- the user feels oriented rather than burdened

A strong setup flow should create the feeling:

> “This already understands the shape of my semester.”

That feeling matters because it sets the tone for everything that follows.

---

## Why This Page Is Important

Semester Setup may look simple, but it does important structural work.

It improves:
- parsing quality
- review clarity
- dashboard organization
- overall product trust

In a product built around academic clarity, that makes it a foundational screen, not just a preliminary form.