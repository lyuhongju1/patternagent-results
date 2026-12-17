# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, row-order structure in g3, was strong in the exploration part but did not hold on the held-out part, so it is not supported. The survey and follow-up tests found no reliable links between columns, and no reliable row-order structure in any other column. The data is consistent with independent columns in no particular order.

## Confirmed (0)

## Failed confirmation (1)

- F32: select(cols=['g3']) | permute_rows (held-out p = 7.38e-01)
