# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one strong candidate was row-order structure in g3. It did not hold on the held-out part, so it is not a reliable finding. It may have been a chance feature of the exploration part or something specific to it. The other columns showed no convincing row-order structure and no convincing links between columns. The data is consistent with mostly independent columns, though weak effects could have gone undetected.

## Confirmed (0)

## Failed confirmation (1)

- F30: select(cols=['g3']) | permute_rows (held-out p = 7.38e-01)
