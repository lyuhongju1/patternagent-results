# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed structure is a dependence between g1 and g3. It was tested with two different shuffles and held on held-out data. The data gave no evidence that g2, logn, cat or int are linked to g3 or g1, and none for any row-order effect. I did not characterise the form of the g1-g3 link, for example whether it is linear or a change in spread. Weak signals in other tests did not survive correction.

## Confirmed (3)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than when g3 is shuffled. So g3 is linked to at least one of the other columns, and the held-out data shows this too.

- origin: survey
- exploration: 152.3 bits saved, p = 1.17e-10
- held-out: 83.3 bits saved, z = 4.28, p = 1.85e-05 (threshold 3.33e-03)

### S20: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes much more regular than when g3 is shuffled. This shows that g1 and g3 are linked, and it holds on held-out data.

- origin: survey
- exploration: 93.3 bits saved, p = 3.51e-51
- held-out: 33.1 bits saved, z = 6.80, p = 1.04e-11 (threshold 3.33e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

A second shuffle gives the same result. Shuffling g1 against the other columns destroys the gain from ordering by g3. This confirms that the g1-g3 link is real, and it holds on held-out data.

- origin: focused
- exploration: 94.5 bits saved, p = 3.66e-37
- held-out: 32.4 bits saved, z = 5.58, p = 2.45e-08 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
