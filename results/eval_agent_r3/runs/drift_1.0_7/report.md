# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The g3 column showed strong row-order structure in the exploration part, but it did not hold up on the held-out part, where the result was weak and not significant at the required level. The combined g1 and g3 result did not hold either. The other columns showed no row-order structure, and the survey found no convincing links between columns. The g3 row-order effect is a lead worth re-testing on more data. It is not an established pattern.

## Confirmed (0)

## Failed confirmation (2)

- F30: select(cols=['g1', 'g3']) | permute_rows (held-out p = 1.36e-01)
- F32: select(cols=['g3']) | permute_rows (held-out p = 1.41e-02)
