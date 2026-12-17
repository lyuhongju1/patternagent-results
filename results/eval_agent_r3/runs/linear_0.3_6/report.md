# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g1 and g3 was strong in the exploration part, but it did not hold in the held-out part. The other columns and the row order showed nothing. The exploration signal may come from chance or from something specific to that part of the data, so the data give no reliable evidence of structure.

## Confirmed (0)

## Failed confirmation (5)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.54e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 4.31e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 3.67e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 3.69e-01)
