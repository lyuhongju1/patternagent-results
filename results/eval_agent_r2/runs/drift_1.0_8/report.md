# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was order structure in g3, which looked strong in the exploration part. On the held-out part it pointed the same way but was not significant enough to count as confirmed. It stays a lead worth rechecking and is not an established finding. The other columns showed no convincing order structure or cross-column links. Beyond that, the data looks mostly like independent noise in the tests run.

## Confirmed (0)

## Failed confirmation (1)

- F29: select(cols=['g3']) | permute_rows (held-out p = 1.30e-02)
