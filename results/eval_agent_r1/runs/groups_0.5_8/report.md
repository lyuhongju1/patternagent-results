# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The apparent link between g2 and g3 was strong in the exploration part, but it did not hold on the held-out part, so I treat it as a chance finding or something specific to the exploration rows. The other survey results were weak and none were followed up. The data show no reliable structure beyond what the shuffles produce. This does not prove there is none. Weak or more complex patterns could exist that these tests could not detect.

## Confirmed (0)

## Failed confirmation (3)

- S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2) (held-out p = 1.00e+00)
- F28: sort_by(bins=20,by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
