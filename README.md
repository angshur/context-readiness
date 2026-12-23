# Context Readiness

A free, 16-question check of whether a company is ready for AI to do real work. It scores four categories, 25 points each, gives a letter grade (A to F) and the three fixes worth the most points.

| Category | The question it asks |
|---|---|
| **Context** | Is what your people know written down where AI can use it? |
| **Joins** | Does anyone own the work that crosses teams? |
| **Judgment** | Does AI work have a named checker? |
| **Proof** | Can you show it worked? |

The method comes from the book *Did It Work? AI in 2027* by Angshuman Rudra.

## Use it
Open `index.html` in a browser. There's no build step, no backend and no tracking. Answers stay in the browser (localStorage), and "Copy a link" puts them in the URL so a result can be shared.

## Host it
Any static host works. For GitHub Pages: Settings → Pages → deploy from the `main` branch, root folder.

## Change it
Questions, answers and fixes are one array (`Q`) at the top of the script. Each answer scores 0 to 3. A category's score is its share of the maximum, times 25. Bands are in `BANDS`.

## Not yet
- Anonymous benchmark ("better than X% of companies like yours"). Needs an opt-in endpoint; none is included.
- Industry and company-size cuts.

## Sources quoted on the result page
- McKinsey State of AI (Aug 2026): about 6% are high performers.
- BCG (2026): "future-built" firms, 7.5%.
- Wharton / GBK AI Adoption Report (Oct 13, 2026): 67% of departments that redesigned workflows report strongly positive returns, against 19%.

Check each against the original before quoting it elsewhere.

## Licence
MIT. See `LICENSE`.
