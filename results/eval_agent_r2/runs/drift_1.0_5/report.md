# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested row-order structure in one of the Gaussian-like columns, but it did not hold on the held-out part, so it is probably a chance result or a feature that does not persist across the data. The survey and follow-up found no reliable links between columns, and no reliable order structure in the other columns. The data is consistent with independent columns in random row order.

## Confirmed (0)

## Failed confirmation (2)

- F30: select(cols=['g1', 'g3']) | permute_rows (held-out p = 4.62e-01)
- F32: select(cols=['g3']) | permute_rows (held-out p = 7.38e-01)
