# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Confirmed: g3 is linked to the other columns, so sorting by g3 makes the whole table compress better than shuffling g3 does. Not confirmed: the narrower claim that g1 alone depends on g3. It was strong in exploration but weak on held-out data, so it may be real but unproven. No evidence was found for row-order structure, or for links involving int, cat, logn or g2. The partner column or columns of g3 remain unidentified.

## Confirmed (1)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than when g3 is shuffled against the other columns. So g3 is linked to one or more of the other columns. This held on the held-out part. The test does not say which column g3 is linked to. The g3-g1 link looked like the likely source in exploration, but it did not hold up on its own in the held-out part.

- origin: survey
- exploration: 99.6 bits saved, p = 7.51e-06
- held-out: 42.2 bits saved, z = 3.38, p = 7.16e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S15: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.29e-01)
- F27: select(cols=['g3', 'g1']) > sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 1.23e-01)
- F28: sort_by(bins=20,by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 1.12e-01)
