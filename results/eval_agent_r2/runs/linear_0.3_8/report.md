# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a dependence between g1 and g3. The reverse-direction test (sorting by g1 and keeping g3) did not hold up on held-out data, so I can't say how strong the link is or what shape it takes. I found no reliable structure involving cat, int, logn or g2. I also found no structure in the row order.

## Confirmed (2)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

Sorting the rows by g1 makes the table compress better than it does when g1 is shuffled. This means g1 is linked to at least one other column. The test does not say which column. The g1–g3 link is the likely one.

- origin: survey
- exploration: 91.8 bits saved, p = 6.11e-05
- held-out: 74.2 bits saved, z = 4.29, p = 1.79e-05 (threshold 3.33e-03)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the neighbouring g1 values are more alike than shuffling g3 would give. So g1 and g3 move together. The link held on the held-out data.

- origin: survey
- exploration: 48.1 bits saved, p = 1.64e-11
- held-out: 36.3 bits saved, z = 7.40, p = 1.37e-13 (threshold 3.33e-03)

## Failed confirmation (1)

- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.23e-01)
