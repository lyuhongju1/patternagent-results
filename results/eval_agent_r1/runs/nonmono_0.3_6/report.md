# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 is linked to the other columns, because sorting by g3 makes the table compress better than a shuffled g3 does. The narrower claim that the link is with g1 was not confirmed on held-out data. No row-order structure, cluster structure, or dependence on cat or int was found. Which columns g3 is linked to remains unresolved.

## Confirmed (1)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than when g3 is shuffled against the other columns. So g3 is linked to one or more of the other columns. The test does not show which columns or what form the link takes. The narrower g3–g1 test did not hold up on held-out data.

- origin: survey
- exploration: 99.6 bits saved, p = 7.51e-06
- held-out: 42.2 bits saved, z = 3.38, p = 7.16e-04 (threshold 3.33e-03)

## Failed confirmation (2)

- S15: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.29e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 1.85e-01)
