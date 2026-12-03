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

## Publish to Google Drive

**Actions → Publish CV to Google Drive → Run workflow** publishes the research
CV PDF committed to `master`. A push to `master` that changes `cv-research.pdf`
also runs the workflow. It updates the existing Drive file when the PDF bytes
change and preserves the share link.

1. Enable the Google Drive API in a Google Cloud project. Create a web OAuth
   client with `https://developers.google.com/oauthplayground` as an authorized
   redirect URI. For a long-lived refresh token, use an Internal app or put an
   External app in Production before authorizing. External apps in Testing
   issue Drive refresh tokens that expire after seven days.
   [Google OAuth setup](https://developers.google.com/identity/protocols/oauth2/web-server)
2. In [OAuth Playground](https://developers.google.com/oauthplayground/), turn on
   **Use your own OAuth credentials**, enter the client ID and secret, and set
   **Access type** to **Offline**. Authorize `https://www.googleapis.com/auth/drive.file`
   and exchange the code for tokens. Save the client ID, client secret, and
   refresh token as `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and
   `GOOGLE_REFRESH_TOKEN` under **Settings → Secrets and variables → Actions**.
3. Open the existing Drive PDF in [Google Picker](https://developers.google.com/workspace/drive/picker/guides/overview)
   using the same Cloud project and OAuth client to grant that client access
   to the file under `drive.file`.
4. Under **Settings → Secrets and variables → Actions → Variables**, set
   `RESEARCH_DRIVE_FILE_ID` to the ID of the existing research CV PDF. Run the
   workflow manually on `master` to verify access.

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

`.gitignore` is an allowlist. Add new files to the allowlist before tracking
them. Regenerate both PDFs before committing content changes.

## Notes

- `\pdfgentounicode=1` in `preamble.tex` keeps the PDFs ATS-readable. Don't
  remove it.
- `CLAUDE.md` carries the same information formatted for Claude Code.
