# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The only candidates were a link between g1 and g3, seen in both sort directions in the exploration data. On the held-out data both candidates saved some bits but fell short of the significance bar. The data therefore gives suggestive but unconfirmed evidence of a g1–g3 relationship. The other columns (logn, g2, cat, int) and the row order showed no reliable structure. A larger sample would be needed to settle the g1–g3 question.

## Confirmed (0)

## Failed confirmation (2)

- S15: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 6.62e-02)
