# Resume Content Guide

How to write and place content in this repo. `README.md` covers the repo
mechanics; this is about what goes on the page.

## Two variants, two audiences

- **`cv-research.tex`** -- AI research internships. Deep learning,
  modelling, reproducible experiments. Coursework section included.
- **`cv-internship.tex`** -- Corporate / startup internships. Shipped
  systems, industry experience, competitive placements. Coursework cut to
  save space; awards section added instead.

They are curated independently, not synced:

- A project earning its place on one CV is not automatically a fit for the
  other -- judge each project against that CV's audience.
- A project missing from one CV is usually a deliberate cut (see the
  header comment in `cv-internship.tex` for the current cut list and
  reasoning), not an oversight. Don't add it back without a reason.
- One page is the hard budget for each. `cv-internship.tex`'s header notes
  the empirical rule of thumb (~18 bullets, no coursework, still fits).

## Bullet formula

- 3-4 bullets per entry, one line each.
- 110-120 characters per line, including spaces and punctuation. Tight to
  the line, not noticeably short.
- Lead with a strong, specific action verb. Don't repeat the same verb
  across bullets in one entry (or across entries where they'd sit close
  together on the page).
- Tech-heavy: name the library, metric, dataset size, or algorithm. Use
  filler words only to hit the line-length target, never to pad meaning.
- Quantify wherever there's a real number: accuracy, latency, dataset
  size, percentage improvement, rank/placement.

Example (from `cv-research.tex`):

```
\resumeItem{Optimized GPU memory by clearing cache between batches, reaching 82.87\% accuracy across 10K CIFAR-10 images}
```

## Dates

`Mon'YY-Mon'YY` -- three-letter month, apostrophe, two-digit year (e.g.
`Jul'23-Jun'28`). Single-month entries use one `Mon'YY` (e.g. `Mar'24`).
No full month names, no four-digit years.

## Deciding where a new project goes

Ask:

1. Is the core contribution modelling/research (architecture, training,
   evaluation) or applied/systems (pipeline, product, infra)? -> research
   vs. internship lean.
2. Does it read as gen-AI/LLM work, or classical ML/optimization? The
   internship CV is currently gen-AI-leaning; classical ML work
   (Gurobi, boosting, clustering) is the first cut candidate there if
   space is tight.
3. Would it push either CV past one page? If yes, it's a cut candidate,
   not a compression target -- don't shrink font or margins to fit
   content; cut a bullet or a whole entry instead.

Record non-obvious cuts as a comment in the CV file (see
`cv-internship.tex`'s header) so a later editor doesn't "fix" what was a
deliberate call.

## Known gaps

`cv-internship.tex`'s header comment tracks open gaps a gen-AI interviewer
would probe (agent/tool-use project, retrieval quality numbers, fine-tuning
work, serving/latency numbers). Check it before adding new gen-AI content
-- a new project may close one of these directly.
