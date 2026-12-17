# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part showed an apparent link between g3 and g1, but it did not hold on the held-out part, so it is most likely chance. The data shows no reliable structure in row order, in the categorical or integer columns, or between the numeric columns. The search was small, so weak effects could still be present and undetected.

## Confirmed (0)

## Failed confirmation (2)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.85e-01)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3) (held-out p = 3.38e-01)
