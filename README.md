# English, in progress.

A writing-first learning archive for the 30-day challenge (29 November – 28 December 2026).

- [Open the archive](https://sogoose.github.io/english-learning-archive/) (requires GitHub Pages deployment).
- [Learning data](archive.json)
- [Web app](index.html)

## Workflow

1. Receive the daily worksheet in ChatGPT and complete the writing prompts there.
2. Get corrections, alternative expressions and explanations.
3. Save verified feedback to archive.json; preserve original submissions, stable IDs, and earlier records. Add a new day or merge a new session into the existing day.
4. Review the cumulative error notebook. Browser-based retest results are local to the browser and are not synchronized to GitHub or ChatGPT.
5. Export the active view via Print / PDF or Word-compatible HTML (.doc, not native .docx).

## Data contract

archive.json is the source of truth. Keep version: 1 and days sorted by day. Each day has day (number), date (ISO), title, vocabulary (word, pos, meaning, collocation, example, optional translation), writingPrompts (strings), quizzes (prompt, options, answer as zero-based index), writing (id, session, score, prompt, original, corrected, advanced, feedback, tags), errors (id, category, original, corrected, rule, writingId, prompt, answer, status), sessions (id, score), optional recall (known, total, missed) and note. Use empty arrays for unsubmitted work and never fabricate scores. Retest items must be unambiguous. IDs must remain unique across days, e.g. 02-01 and e02-01. Multiple writing submissions per day should append distinct IDs. Read the current file and use its current SHA before updating. Keep this archive public only if you intend your learning records to be visible to others.

## GitHub Pages

In Settings → Pages, select Deploy from a branch → main → / (root) and Save. No build step or external service is required.