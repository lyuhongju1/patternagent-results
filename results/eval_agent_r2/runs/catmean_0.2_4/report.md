# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part hinted that g3 and cat are linked. The held-out part did not confirm it. It pointed the same way but was too weak to count. I can't call this a real pattern. The data show no confirmed link between columns and no confirmed structure in row order.

## Confirmed (0)

## Failed confirmation (3)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.30e-01)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 2.53e-01)
- F28: sort_by(bins=8,by=['g3'],keep=['cat']) | permute_column(col=cat) (held-out p = 6.15e-02)
