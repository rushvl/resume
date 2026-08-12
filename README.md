# Resume

LaTeX resume, two variants sharing one preamble. Forked from
[Jake Gutierrez's resume](https://github.com/jakegut/resume).

## Files

| File | What it is | Edits affect |
|---|---|---|
| `preamble.tex` | Packages, page geometry, fonts, custom commands (`\resumeItem`, etc.) | Both CVs |
| `shared/header.tex` | Name, phone, email, LinkedIn, GitHub | Both CVs |
| `shared/education.tex` | Degree, CGPA | Both CVs |
| `shared/coursework.tex` | Course lists | Research CV only (internship CV doesn't `\input` it) |
| `cv-research.tex` | AI research internship variant — deep learning / modelling work | Research CV only |
| `cv-internship.tex` | Corporate / startup internship variant — shipped systems, industry experience | Internship CV only |
| `cv-research.pdf`, `cv-internship.pdf` | Generated output, committed to git | — |

`cv-research.tex` and `cv-internship.tex` are curated independently for
different audiences. A project on one isn't evidence it belongs on the
other. See `cv-internship.tex`'s header comment for the list of what was
deliberately cut and why.

## Build

```bash
latexmk -pdf cv-research.tex cv-internship.tex
```

No `latexmk`:

```bash
pdflatex cv-research.tex
pdflatex cv-internship.tex
```

Clean aux files:

```bash
latexmk -c cv-research.tex cv-internship.tex
```

## Editing

- Contact info, degree, CGPA, coursework -> matching file in `shared/`.
- Fonts, margins, spacing -> `preamble.tex` (commented font options and
  margin tweaks are already in there, just uncomment).
- Projects, skills, section order for one CV -> inline in that CV's `.tex`
  file.

Custom commands, all defined in `preamble.tex`:

- `\resumeSubheading{Title}{Date}{Company}{Location}` -- job/education header
- `\resumeProjectHeading{Title}{Date}` -- project header
- `\resumeItem{Text}` -- one bullet
- `\resumeSubHeadingListStart` / `...ListEnd` -- wraps a section's entries
- `\resumeItemListStart` / `...ListEnd` -- wraps a set of bullets

For bullet-writing conventions (length, tone, action words) and which CV a
project belongs on, see [RESUME_GUIDE.md](RESUME_GUIDE.md).

## Git

`.gitignore` is an allowlist -- everything is ignored except tracked
sources, the two PDFs, `.gitignore`, `CLAUDE.md`, `README.md`, and
`RESUME_GUIDE.md`. A new source file must be added to the allowlist or git
silently skips it. Regenerate both PDFs before committing content changes.

## Notes

- `\pdfgentounicode=1` in `preamble.tex` keeps the PDFs ATS-readable. Don't
  remove it.
- `CLAUDE.md` carries the same information formatted for Claude Code.
