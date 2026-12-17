# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was order structure in g3 along the row order. It was very strong in the exploration part. On the held-out part it pointed the same way but was weaker, and it did not meet the confirmation threshold. So it stays suggestive and is not established. The other columns (g1, g2, logn, int, cat) showed no sign of row-order structure, and the survey found no convincing links between columns. More data would be needed to settle whether g3 really drifts or is serially dependent.

## Confirmed (0)

## Failed confirmation (1)

- F29: select(cols=['g3']) | permute_rows (held-out p = 1.30e-02)
