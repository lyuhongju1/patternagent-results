# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a link between g1 and g3. The data showed no reliable row-order structure. It showed no reliable dependence of the other columns (cat, g2, int, logn) on each other or on g1 and g3. Follow-up tests of g2 depending on g1 and g3, and of cat changing the g1-g3 link, found nothing. The wider tests were limited in number, so weak effects may remain undetected.

## Confirmed (2)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the table compress better than when g1 is shuffled against the other columns. So g1 is related to at least one other column. Together with the other finding, this most likely reflects its link with g3. This held on the held-out data.

- origin: survey
- exploration: 91.8 bits saved, p = 6.11e-05
- held-out: 74.2 bits saved, z = 4.29, p = 1.79e-05 (threshold 5.00e-03)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, the g1 values become more compressible than after g3 is shuffled. So g1 tends to change smoothly with g3. This held on the held-out data.

- origin: survey
- exploration: 48.1 bits saved, p = 1.64e-11
- held-out: 36.3 bits saved, z = 7.40, p = 1.37e-13 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
