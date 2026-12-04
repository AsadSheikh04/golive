# GoLive — Digital Health Readiness Assessment

An AI-assisted educational prototype exploring implementation readiness for healthcare technology projects. Intended for portfolio demonstration, not real clinical or organizational go-live decisions.

## Run
Open `index.html` in a browser. No dependencies or backend. To publish via GitHub Pages, put `index.html` in the repository root and select Settings → Pages → Deploy from a branch → main → /(root) → Save.

## Features
- Seven weighted readiness domains, five mandatory gates
- Evidence notes, suggested action owners, example scenario
- Live scoring, browser-local draft persistence, text export and print/PDF

## Model
Not met = 0; Partial = 1; Met = 2. Not assessed is excluded from the provisional weighted score but prevents a readiness recommendation. Ready for governance review requires all domains assessed, all mandatory gates met, no unmet domains, and a weighted score of at least 80%. Weights and thresholds are illustrative and unvalidated. Formal governance approval is always required. Do not enter real patient or confidential organizational information.

## Validation checklist (to complete before claiming testing)
- Load example: expect 67.5% rounded to 68%, 3/5 gates met, further preparation required.
- Mark everything met: expect 100%, 5/5 gates met, ready for governance review.
- Mark a mandatory gate partial: expect further preparation required even if the score is high.
- Leave a domain unassessed: expect assessment incomplete.
- Export report, verify it reflects current ratings and notes; reload and check saved draft.
- Document your own changes, rationale, and test results.

## Attribution
Initial design, assessment logic and code generated with AI assistance. Portfolio owner should review and adapt the criteria, weights and assumptions, and record their own contributions. This is not a validated clinical readiness framework.
