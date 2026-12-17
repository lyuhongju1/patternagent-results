# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, the g3 column looked strongly ordered by row, so neighbouring values resembled each other. On the held-out part the same effect was much weaker and did not pass the required threshold. I therefore can't call it a real pattern. It may be a weak real effect, but this data doesn't establish it. The other columns showed no clear structure in row order or in links between columns.

## Confirmed (0)

## Failed confirmation (2)

- F29: select(cols=['g1', 'g3']) | permute_rows (held-out p = 1.36e-01)
- F32: select(cols=['g3']) | permute_rows (held-out p = 1.41e-02)
