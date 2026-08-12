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

**Compile to PDF:**
```bash
latexmk -pdf resume.tex
```

Or if `latexmk` is not available:
```bash
pdflatex resume.tex
```

**Clean auxiliary files:**
```bash
latexmk -c resume.tex
# Or manually delete: .aux, .log, .out, .fls, .fdb_latexmk, .synctex.gz
```

## File Structure

- **resume.tex** – Main LaTeX document. Contains all content and preamble configuration.
- **resume.pdf** – Generated output (committed to git).
- Auxiliary files (auto-generated on compile, excluded from git except .pdf).

## How to Customize

### Basic Info (Header)
Edit lines 116–120 to update name, phone, email, LinkedIn, and GitHub links.

### Sections
Resume uses four main sections:
- **Education** (lines 124–132) – `\resumeSubheading{University}{Location}{Degree}{Dates}`
- **Experience** (lines 136–179) – `\resumeSubheading` for positions, `\resumeItem` for bullets
- **Projects** (lines 183–201) – `\resumeProjectHeading` and `\resumeItem` for descriptions
- **Technical Skills** (lines 207–215) – Comma-separated lists by category

### Custom Commands Reference
- `\resumeSubheading{Title}{Date}{Company}{Location}` – Job/education header with two-column layout
- `\resumeItem{Text}` – Single bullet point with proper spacing
- `\resumeSubHeadingListStart` / `\resumeSubHeadingListEnd` – Container for sections
- `\resumeItemListStart` / `\resumeItemListEnd` – Container for bullet lists
- `\resumeProjectHeading{Title}{Date}` – Project header

### Font & Styling Options
Lines 26–34 have commented font packages (Fira Sans, Roboto, Cormorant, Charter, etc.). Uncomment one to change the typeface.

### Layout Adjustments
Lines 43–48 contain commented margin/spacing tweaks. Uncomment and modify values to adjust page layout.

## ATS Compatibility
The template includes `\pdfgentounicode=1` (line 62) to ensure the PDF is machine-readable by Applicant Tracking Systems. Preserve this when editing.

## Git Strategy
Only resume.tex and resume.pdf are tracked. Regenerate resume.pdf locally before committing if content changes.
