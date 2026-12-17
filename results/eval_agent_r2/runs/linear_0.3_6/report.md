# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The g1–g3 link looked strong in the exploration part, but none of the candidates held on the held-out part, so it is not established. The other columns (g2, logn, int, cat) and the row order showed no pattern. The exploration signal may be chance or an artifact of how the sort-based compression works, for example through shared outliers. It would need fresh data to settle.

## Confirmed (0)

## Failed confirmation (5)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.54e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 4.31e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 3.69e-01)
- F28: sort_by(bins=20,by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 3.38e-01)
