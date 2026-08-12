# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Editing Guidelines

**Scope & Minimalism:**
- Make only the specific changes requested. If asked to "change X", locate X and change only that — do not refactor, reorganize, or touch unrelated sections.
- No large edits or cleanup passes unless explicitly requested.
- User will primarily make content changes (text, bullets, dates) — do not modify formatting, spacing, or styling unless specifically instructed.

**Date Format:**
Use 3-letter month abbreviations and 2-digit years with format: `Mon'YY-Mon'YY` (e.g., `Jul'23-Jun'28`). Do not use full month names or 4-digit years.

**CV Bullet Generation:**
When asked to generate CV/resume bullet points for something (a project, role, achievement):
- 3-4 bullets max, one line each.
- 110-120 characters per line, including spaces and punctuation.
- Lead each bullet with a strong, relevant action word — do not repeat the same action word across bullets.
- Keep it tech-heavy and impactful; use filler words only when needed to fill the line length.

## Project Overview

This is a LaTeX-based resume template forked from [Jake Gutierrez's resume](https://github.com/jakegut/resume). It generates a professional PDF resume with customizable sections for education, experience, projects, and technical skills.

## Build & Compilation

**Compile both CVs to PDF:**
```bash
latexmk -pdf cv-research.tex cv-internship.tex
```

Or if `latexmk` is not available:
```bash
pdflatex cv-research.tex
pdflatex cv-internship.tex
```

**Clean auxiliary files:**
```bash
latexmk -c cv-research.tex cv-internship.tex
# Or manually delete: .aux, .log, .out, .fls, .fdb_latexmk, .synctex.gz
```

## File Structure

Two CV variants share one preamble and the content blocks that are identical
across both. Divergent content (projects, skills, section order) lives inline
in each variant.

- **preamble.tex** – Packages, page geometry, section formatting, custom commands. Shared by both CVs; edit styling here only.
- **shared/header.tex** – Name, phone, email, LinkedIn, GitHub.
- **shared/education.tex** – Degree and CGPA.
- **shared/coursework.tex** – Course lists.
- **cv-research.tex** – For **AI research internships**. Deep-learning and modelling work only.
- **cv-internship.tex** – For **corporate / startup internships**. Shipped LLM systems, industry experience, competitive placements.

The two variants target different audiences and are curated independently.
A project belonging on one is not evidence it belongs on the other, and a
project missing from one is usually a deliberate cut, not an oversight —
do not "sync" content between them or flag one as out of date.
- **cv-research.pdf**, **cv-internship.pdf** – Generated output (committed to git).
- Auxiliary files (auto-generated on compile, excluded from git except the two .pdf files).

## How to Customize

### Which file to edit
- Name, contact, degree, CGPA, coursework → the matching file in `shared/`. Changes hit both CVs.
- Fonts, margins, spacing, bullet commands → `preamble.tex`. Changes hit both CVs.
- Projects, skills, section order → inline in `cv-research.tex` or `cv-internship.tex`. Changes hit one CV only.

A variant drops a shared block by removing its `\input` line — no other change needed.

### Sections
Both CVs use `\section{...}` blocks in this shape:
- **Education** – `\resumeSubheading{University}{CGPA}{Degree}{Dates}`
- **Internships and Projects** – `\resumeProjectHeading` for the title/date row, `\resumeItem` for bullets
- **Competition/Conference** – same commands as Projects
- **Skills and Expertise** – comma-separated lists by category
- **Coursework Information** – `$|$`-separated lists by category

### Custom Commands Reference
- `\resumeSubheading{Title}{Date}{Company}{Location}` – Job/education header with two-column layout
- `\resumeItem{Text}` – Single bullet point with proper spacing
- `\resumeSubHeadingListStart` / `\resumeSubHeadingListEnd` – Container for sections
- `\resumeItemListStart` / `\resumeItemListEnd` – Container for bullet lists
- `\resumeProjectHeading{Title}{Date}` – Project header

### Font & Styling Options
`preamble.tex` has commented font packages (Fira Sans, Roboto, Cormorant, Charter, etc.) under the FONT OPTIONS banner. Uncomment one to change the typeface for both CVs.

### Layout Adjustments
`preamble.tex` contains commented margin/spacing tweaks under "Adjust margins". Uncomment and modify values to adjust page layout for both CVs.

## ATS Compatibility
`preamble.tex` includes `\pdfgentounicode=1` to ensure the PDFs are machine-readable by Applicant Tracking Systems. Preserve this when editing.

## Git Strategy
`.gitignore` is an allowlist: everything is ignored except the tracked sources (`preamble.tex`, `shared/*.tex`, `cv-research.tex`, `cv-internship.tex`), the two generated PDFs, `.gitignore`, `CLAUDE.md`, `README.md`, and `RESUME_GUIDE.md`. A new source file must be added to the allowlist or git will silently skip it. Regenerate both PDFs locally before committing if content changes.

`README.md` covers repo mechanics for humans; `RESUME_GUIDE.md` covers bullet-writing conventions and which CV a project belongs on. Keep both in sync with this file when editing conventions.

## Verifying a Structural Change
When changing `preamble.tex` or moving content between files without intending a visual change, confirm the output is untouched by building with deterministic PDF metadata and comparing hashes:

```bash
pdflatex -jobname=check "\pdfinfoomitdate=1 \pdfsuppressptexinfo=-1 \pdftrailerid{} \input{cv-research.tex}"
```

Build before and after, hash both `check.pdf` files. Identical hashes mean the restructure was purely mechanical. (`\pdfvariable` does not exist in pdfTeX — that primitive is LuaTeX-only.)
