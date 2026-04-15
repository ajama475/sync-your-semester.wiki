# Frontend

## Overview

The frontend is the core of **Sync Your Semester** in Phase 1.

It is responsible for the full student-facing workflow:
- semester setup
- syllabus upload
- extraction review
- candidate verification
- task organization
- weekly planning visibility

Because the product is local-first in Phase 1, the frontend is not just a presentation layer. It also coordinates much of the parsing, review, and state flow in the browser.

---

## Stack

- **Next.js** (App Router)
- **React**
- **Tailwind CSS**
- **lucide-react** for icons

This stack was chosen to support:
- fast iteration
- a structured dashboard UI
- local-first browser workflows
- flexible component design for upload, review, and planning views

---

## Frontend Responsibilities

The frontend handles several major responsibilities:

### 1. Semester Setup
Collects the academic context needed for parsing:
- semester start date
- semester end date
- course name
- optional course code

### 2. Syllabus Upload
Allows students to upload one or more PDF syllabi and associate them with courses.

### 3. Review Experience
Displays extracted deadline candidates with confidence, evidence, and review actions.

### 4. Verification Flow
Lets students approve, edit, or reject extracted items.

### 5. Task Display
Shows verified tasks in a calm academic interface, including horizon-based views like:
- Today
- This Week
- Next Week

### 6. Local State Management
Stores extraction results, review decisions, and verified tasks for the current user session and Phase 1 persistence model.

---

## Routes

These route descriptions should reflect the current product direction rather than the older PanicButton framing.

- `/` — main app entry point, which may include landing, semester setup, and the primary workflow depending on the current build
- `/setup` — semester setup flow
- `/review` — extraction review and verification interface
- `/dashboard` — verified task dashboard and horizon view

If the app currently uses a simpler route structure, that is fine. The important thing is that the route design should evolve toward the real product flow rather than a single upload screen.

---

## Core Components

### Semester Setup
**Role:**  
Captures semester dates and course information before parsing begins.

**Responsibilities:**
- collect semester boundaries
- add and remove courses
- associate uploaded syllabi with the correct course
- provide the date context needed for extraction

---

### Syllabus Upload
**Role:**  
Handles PDF upload and the early file-processing experience.

**Responsibilities:**
- drag-and-drop upload
- file picker support
- upload state feedback
- file-to-course mapping
- basic parse status messaging

---

### Review Queue
**Role:**  
Presents extracted deadline candidates for human review.

**Responsibilities:**
- show candidate title, type, date, and course
- display confidence and flags
- organize candidates into a reviewable list
- prioritize stronger candidates first

---

### Inspector
**Role:**  
Shows the details of the currently selected candidate and supports verification.

**Responsibilities:**
- edit title, type, date, and time
- show source snippet and evidence
- surface matched keywords or extraction signals
- warn when confidence is low
- support approve / edit / reject actions

This is one of the most important frontend surfaces because it directly supports trust.

---

### Master Ledger View
**Role:**  
Displays approved tasks as the verified academic record.

**Responsibilities:**
- show all approved tasks across courses
- support filtering and sorting
- preserve one clean source of truth for the semester

---

### Horizon View
**Role:**  
Transforms verified tasks into a calmer planning interface.

**Responsibilities:**
- group tasks into Today, This Week, and Next Week
- apply urgency styling
- help students understand what matters now without reading a full calendar

This view is a major retention surface in the product.

---

## Current File Structure

Adjust this section to match the codebase as it exists today.

Example structure:

- `frontend/app/components/` — shared UI components
- `frontend/app/globals.css` — global styles and design tokens
- `frontend/app/page.tsx` — entry point
- `frontend/lib/parser/` — PDF parsing helpers
- `frontend/lib/extract/` — candidate detection and scoring logic
- `frontend/lib/tasks/` — task shaping and ledger logic

If these files still exist under older naming, you can document them honestly while signaling future cleanup.

For example:

### `PanicUpload`
**File:** `frontend/app/components/PanicUpload.tsx`  
**Role:**  
Legacy-named component that currently orchestrates the core upload and extraction workflow.

**Responsibilities:**
- trigger PDF parsing
- run extraction
- manage candidate state
- coordinate selection and inspector behavior

**Note:**  
This component name reflects an earlier product identity and should eventually be renamed to match **Sync Your Semester**.

---

### `UploadCard`
**File:** `frontend/app/components/UploadCard.tsx`  
**Role:**  
Handles drag-and-drop and file selection interactions for syllabus upload.

---

### `DeadlineList`
**File:** `frontend/app/components/DeadlineList.tsx`  
**Role:**  
Displays extracted candidates in a reviewable list and supports item selection.

---

### `Inspector`
**File:** `frontend/app/components/Inspector.tsx`  
**Role:**  
Provides detailed inspection and editing controls for the selected candidate.

---

## Styling and Theme

Global theme variables and utility classes live in:

- `frontend/app/globals.css`

The visual direction should support the product’s core tone:
- calm
- structured
- student-facing
- restrained
- trustworthy

The frontend should avoid:
- flashy gradients
- glass-heavy styling
- startup-like AI visuals
- decorative effects that weaken clarity

### Design Priorities
- clean information hierarchy
- practical spacing
- dashboard readability
- restrained color usage
- urgency cues that feel useful, not dramatic

---

## Utility Classes

If these utilities currently exist, document them clearly and decide whether they still match the intended design direction.

Examples:

- `.bento-card` — card container styling for grouped dashboard content
- `.glass` — translucent surface treatment, if still used
- `.upload-zone-active` — active drag-and-drop state styling

### Naming Note
Some utility names may reflect earlier visual experimentation. As the product matures, styling names should move toward a calmer and more durable design system.

---

## Frontend Design Goal

The frontend should make students feel oriented quickly.

A good frontend experience for Sync Your Semester should answer:

- What did the system find?
- How trustworthy is it?
- What needs my review?
- What matters right now?

That is more important than visual novelty.