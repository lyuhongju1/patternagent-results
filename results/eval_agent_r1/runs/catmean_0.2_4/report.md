# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. In the exploration part, g3 and the category column looked linked, but none of the three candidate tests held on the held-out part. The held-out gains were in the same direction but small and not significant, so this may be a weak real effect or chance. The data show no evidence of row-order structure. Links among the other columns were not distinguishable from shuffles in the tests run. A larger sample would be needed to settle the g3-category link.

## Confirmed (0)

## Failed confirmation (3)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.30e-01)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.84e-01)
- F28: sort_by(bins=4,by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 4.06e-02)
