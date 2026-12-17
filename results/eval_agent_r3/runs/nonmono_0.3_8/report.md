# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. An apparent link between g3 and g1 passed the exploration threshold but did not hold on the held-out data, so it is most likely chance. The rest of the survey showed nothing distinguishable from noise: no clear row-order structure, no clear group or cluster structure involving cat or int, and no clear links among g2 and logn. The data is consistent with largely independent columns, though a weak effect could be missed with this sample size.

## Confirmed (0)

## Failed confirmation (2)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.23e-01)
- F28: sort_by(bins=4,by=['g3'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 7.69e-01)
