# Sync Your Semester Wiki

**Sync Your Semester** is a local-first academic planning app that helps students turn syllabus PDFs into a clear, trusted view of their semester.

It allows students to upload course syllabi, review extracted deadlines with visible source proof, and organize verified tasks into one calm academic dashboard.

---

## Quick Start

1. Open the app
2. Set your semester dates and add your courses
3. Upload one or more syllabus PDFs
4. Review extracted deadlines with confidence and source snippets
5. Approve, edit, or reject each item
6. View verified tasks in your semester dashboard

---

## What Sync Your Semester Is

- A syllabus-powered academic planning tool
- A local-first system for extracting and reviewing course deadlines
- A student-focused dashboard for seeing what matters today, this week, and next week
- A trust-based workflow that shows where each extracted item came from in the PDF

---

## What Sync Your Semester Is Not

- A generic productivity app
- A replacement for your university LMS or official course materials
- A system that expects users to blindly trust automatic extraction
- A full calendar platform or heavy task management suite

---

## Core Product Principles

- **Clarity over complexity**  
  The goal is to reduce academic stress, not add more system overhead.

- **Visible proof over invisible automation**  
  Every extracted item should be easy to verify against the original syllabus.

- **Review before trust**  
  Students approve extracted information instead of manually building everything from scratch.

- **Honest handling of uncertainty**  
  When confidence is low, the app should say so clearly and support manual correction.

- **Academic context first**  
  The product is designed specifically for semester planning, not general life organization.

---

## Repository Map

- `frontend/` — Next.js app, parsing flow, review experience, and dashboard UI
- `docs/` — product notes, planning, and project direction
- `backend/` — optional or future-facing infrastructure, not required for Phase 1

---

## Main Workflow

1. **Semester Setup**  
   Add semester dates and course information so the app can interpret deadlines correctly.

2. **Syllabus Upload**  
   Upload one or more PDF syllabi and map each one to a course.

3. **Extraction**  
   The app identifies likely academic deadlines such as assignments, labs, quizzes, midterms, exams, and projects.

4. **Review**  
   Extracted items are shown with confidence levels, source snippets, and review actions.

5. **Verification**  
   Students approve, edit, or reject each extracted item.

6. **Dashboard**  
   Verified tasks are organized into a calm semester view with sections like Today, This Week, and Next Week.

---

## Wiki Pages

- [Architecture](Architecture)
- [Frontend](Frontend)
- [Parsing Engine](Parsing-Engine)
- [PDF Review Flow](PDF-Review-Flow)
- [Semester Setup](Semester-Setup)
- [Master Ledger](Master-Ledger)
- [Horizon View](Horizon-View)
- [Demo & Testing](Demo--Testing)
- [Contributing](Contributing)
- [Design Plan](Design)

---

## Current Scope

Phase 1 focuses on:

- local PDF parsing
- confidence-ranked extraction
- reviewable deadline verification
- academic task organization
- calm weekly planning views

Phase 1 does **not** focus on:

- LMS integrations
- automatic syncing with outside systems
- collaborative workflows
- complex productivity features

---

## Project Goal

Sync Your Semester exists to help students feel:

> “I know what is coming. I am not behind. Nothing is sneaking up on me.”