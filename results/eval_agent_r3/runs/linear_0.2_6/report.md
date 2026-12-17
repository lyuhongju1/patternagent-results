# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested a link between g1 and g3, but it did not hold up on the held-out part. The held-out savings pointed the same way but were not significant. The other columns and the row order showed nothing. The g1–g3 link is a lead that would need more data to settle. It is not a finding.

## Confirmed (0)

## Failed confirmation (4)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.00e+00)
- S17: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.23e-02)
- F28: sort_by(bins=8,by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.40e-01)
