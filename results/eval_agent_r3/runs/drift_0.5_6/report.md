# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was row-order structure in g3. It looked strong in the exploration part but did not hold on the held-out part, so it is not a reliable finding. The other columns showed no clear links to each other or to the row order, and cat, int and logn showed nothing in any test. Any weak order effect in g3 would need new data to check.

## Confirmed (0)

## Failed confirmation (1)

- F29: select(cols=['g3']) | permute_rows (held-out p = 3.08e-01)
