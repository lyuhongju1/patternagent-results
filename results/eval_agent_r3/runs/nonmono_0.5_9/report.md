# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a reproducible link between g1 and g3. Ordering rows by g3 makes g1 easier to compress. The reverse view, ordering by g1, did not confirm on held-out data. The data showed no reliable link for int, logn, cat or g2, and no reliable structure in row order. The direction and shape of the g1-g3 link are not settled.

## Confirmed (2)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

When rows are ordered by g3, the table compresses better than it does with g3 shuffled. So g3 is tied to at least one other column, and the tie holds on the held-out data.

- origin: survey
- exploration: 112.3 bits saved, p = 1.67e-07
- held-out: 71.6 bits saved, z = 4.53, p = 5.86e-06 (threshold 2.00e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 column becomes more compressible than it does when g3 is shuffled. So g1 and g3 are linked, and the link holds on the held-out data.

- origin: focused
- exploration: 78.7 bits saved, p = 9.09e-42
- held-out: 59.6 bits saved, z = 11.32, p = 1.03e-29 (threshold 2.00e-03)

## Failed confirmation (3)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S19: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
- F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
