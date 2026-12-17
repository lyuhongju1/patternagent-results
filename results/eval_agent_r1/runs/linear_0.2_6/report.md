# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g1 and g3 looked linked, but the held-out part did not support this at the required level. Held-out gains were weak and in the same direction for some tests, so a real but small g1-g3 link is possible but unproven. The data showed no reliable structure involving cat, int, logn, g2 or row order.

## Confirmed (0)

## Failed confirmation (4)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.00e+00)
- S17: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1) (held-out p = 3.69e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.23e-02)
