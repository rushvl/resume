# Repository instructions

This repository builds two one-page LaTeX CVs from a shared preamble. It uses a template based on [Jake Gutierrez’s resume](https://github.com/jakegut/resume).

## Choose the right file

| File | Purpose |
| --- | --- |
| `cv-research.tex` | AI research internships and research assistant roles. Prioritize modeling, deep learning, and reproducible experiments. This variant includes coursework. |
| `cv-internship.tex` | Corporate and startup internships, currently oriented toward generative AI. Prioritize shipped systems, industry experience, and competitive placements. This variant includes awards and omits coursework. |
| `shared/header.tex` | Contact information and profile links for both CVs. |
| `shared/education.tex` | Degree and CGPA for both CVs. |
| `shared/coursework.tex` | Course lists used by the research CV. |
| `preamble.tex` | Shared packages, typography, geometry, section styling, and LaTeX commands. |
| `cv-research.pdf`, `cv-internship.pdf` | Generated PDFs tracked in Git. |

- Keep edits limited to the requested content. Preserve formatting, spacing, and styling unless the user requests a layout change. Use `preamble.tex` for shared styling changes. Preserve `\pdfgentounicode=1` for machine-readable PDFs.
- Curate each CV independently. Edit projects, skills, and section order inside the relevant variant. Read the header of `cv-internship.tex` for intentional cuts and gaps before adding content there. Record non-obvious cuts in the relevant source file.
- Keep each CV to one page. If space is tight, cut a bullet or an entry. Keep existing font sizes and margins. Roughly 18 bullets without coursework is the internship CV’s current rule of thumb.
- When space is tight on the internship CV, consider cutting classical ML and optimization entries first if they contribute less to the current audience. Its header tracks gaps in agent tool use, retrieval evaluation, fine-tuning and efficiency, and serving measurements.

## Write and format entries

- Use `Mon'YY-Mon'YY` for date ranges and `Mon'YY` for single months, such as `Jul'23-Jun'28` and `Mar'24`.
- When adding or replacing a CV entry, ask the user for the date if they have not provided it. Wait for their answer before finalizing the entry.
- Use three to four single-line bullets per full entry. Aim for 110–120 characters of visible text, including spaces and punctuation. Verify line wrapping and even spacing in the rendered PDF.
- Start each bullet with a specific action verb and vary nearby verbs. Lead with a measured result when available. Use concrete details such as dataset size, model size, input length, or test settings to keep technical bullets concise and specific.
- When drafting from a tutorial or walkthrough, pull out useful metrics and settings. Use confirmed results from your own run in the CV. Keep tutorial-only results in drafting notes until you can confirm them against your run. Name the evaluation split when known and distinguish dataset size from the number of examples used.
- Use `Self Project` for personal projects. Use the relevant event, competition, or internship affiliation for work done in those settings.
- Use `\resumeSubheading{Title}{Date}{Organization}{Location}` for standard two-column entries. For education, follow `shared/education.tex`, which uses the fields for institution, CGPA, degree, and dates.
- Use `\resumeProjectHeading{Title}{Date}` for project and competition titles and `\resumeItem{Text}` for bullets. Wrap entries in `\resumeSubHeadingListStart` and `\resumeSubHeadingListEnd`, and bullets in `\resumeItemListStart` and `\resumeItemListEnd`.
- Follow each variant’s existing section order and list format. Skills are grouped into comma-separated categories. Coursework uses `$|$` between courses.

## Build and verify

Build both variants from the repository root.

```bash
latexmk -pdf cv-research.tex cv-internship.tex
```

If `latexmk` is unavailable, compile each variant directly.

```bash
pdflatex cv-research.tex
pdflatex cv-internship.tex
```

Verify that affected PDFs are one page and check the changed sections for wrapping or clipping. Regenerate both tracked PDFs before committing CV content or layout changes. To clean auxiliary files while retaining PDFs, run `latexmk -c cv-research.tex cv-internship.tex`.

For a structural refactor intended to preserve the rendered output, build the affected CVs before and after using the same engine and options, then compare the PDF hashes. The following pdfTeX command omits variable metadata. Save the baseline before building again and substitute `cv-internship.tex` when checking that variant.

```bash
pdflatex -jobname=check '\pdfinfoomitdate=1 \pdfsuppressptexinfo=-1 \pdftrailerid{} \input{cv-research.tex}'
```

`.gitignore` is an allowlist. Add an exception when introducing a file that should be tracked. Keep LaTeX auxiliary files out of Git.
