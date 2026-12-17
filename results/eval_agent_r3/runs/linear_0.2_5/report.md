# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed on the held-out data. The exploration part suggested a link between g1 and g3. On held-out data it was weak or absent, and one version showed only a hint, so I can't treat it as real. The other columns (cat, int, logn, g2) and the row order showed nothing reliable. The data are consistent with mostly independent columns. A weak g1-g3 relation is possible but unconfirmed.

## Confirmed (0)

## Failed confirmation (4)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.92e-01)
- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.00e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.77e-03)
- F28: sort_by(bins=8,by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.15e-01)
