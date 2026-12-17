# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was row-order structure in g3. It was strong in the exploration part, but it did not hold up on the held-out part, where it was only suggestive. The data does not show reliable structure in the other columns, or reliable links between columns. The g3 pattern is a possible lead that would need more data to settle, and it is not an established result.

## Confirmed (0)

## Failed confirmation (1)

- F27: select(cols=['g3']) | permute_rows (held-out p = 6.15e-02)
