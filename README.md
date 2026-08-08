# ResumeFit

**Will your CV get past the filter?**

Most job applications are screened by keyword-matching software (ATS) before a
human ever reads them. Give ResumeFit your CV and the job — by link or pasted —
and it tells you what a screener can actually read off your CV, which of the
job's words are missing, and stronger ways to phrase what you've really done.

👉 **Try it:** https://rahulatrkm.github.io/resumefit/

## Three ways to score it, and you choose

**ATS check** — the default. Deterministic, runs entirely in your browser, and
returns instantly. It does the dull thing real screening software does: find
your contact details, split the CV on headings it recognises, parse your dates,
and match the job ad's words. It reads the *shape* of a PDF too, so it can tell
you the thing that costs people most — a two-column layout, which extraction
reads straight across into nonsense. Every point traces to a rule, and the same
CV always gives the same number.

**AI review** — a written critique of how you fit this job: gaps, strengths, and
before/after rewrites of your bullets. Judgement rather than arithmetic, so it
will not say exactly the same thing twice.

**HackerRank rubric** — the scoring rubric from
[interviewstreet/hiring-agent](https://github.com/interviewstreet/hiring-agent),
which HackerRank open-sourced under MIT and which is widely called "HackerRank's
ATS". Its own README says plainly that it is **not an ATS**: it was built to rank
the 50–60,000 intern applications HackerRank receives a year so humans know
which to read first. Open source and personal projects are 65 of its 100 base
points, so it scores an engineer whose best work sits in a private company repo
well below a student with a busy GitHub — by design. The original also runs six
chained model calls whose scores swing by roughly ±15 points on identical input,
so treat any single number as a band, not a measurement.

## What you get

- 🎯 **A score** — machine-readability and job match, reported separately
- 🔍 **Missing keywords**, marked required or nice-to-have, with abbreviations
  understood (K8s counts as Kubernetes, JS as JavaScript)
- 🧾 **Parse checks** — contact details, standard headings, readable dates,
  single-column layout, text-layer, margins
- 🧩 **Gaps + how to close them**
- ✍️ **Stronger rewrites** of your bullet points (before → after)
- 📌 **A tailored summary line** you can use

## The job by link

Paste a link and it will try to read the ad. The fetch happens server-side
because no browser is allowed to fetch another site's page. Plenty of boards
refuse that too — LinkedIn and Indeed serve a login wall to anything that is not
a signed-in browser — in which case it says so and you paste the text instead.

## Principles

- **It never invents experience for you.** It suggests better ways to phrase what
  you already have.
- **Nothing is stored.** No signup, no account, free.
- The ATS check **never leaves your browser**. Nothing is uploaded at all.
- It's an **assessment to help you improve**, not a hiring decision.

## Tech

A static page. The ATS engine is plain JavaScript in the page with no
dependencies; the other two modes call a small free AI backend. PDFs are read in
the browser by pdf.js, pinned to a hash that is checked before it is allowed to
run. No build step, no tracking.

`resumefit.test.mjs` runs the scoring engine straight out of `index.html`, so
the tests cannot drift from the shipped rules.

## License

MIT.
