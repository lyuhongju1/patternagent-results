# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust pattern: g1 and g3 are related, and the link held on held-out data. We did not characterise its exact shape. We found no reliable link of g3 to g2, and no reliable links involving cat, int or logn. We also found no structure in the row order. A possible difference in the g1-g3 relation across categories was not established.

## Confirmed (3)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

When rows are ordered by g3, the table compresses better than when g3 is shuffled against the other columns. So g3 is linked to at least one other column. This held on the held-out data.

- origin: survey
- exploration: 152.3 bits saved, p = 1.17e-10
- held-out: 83.3 bits saved, z = 4.28, p = 1.85e-05 (threshold 3.33e-03)

### S20: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 much more regular than it is when g3 is shuffled. g1 and g3 are therefore related. This held on the held-out data.

- origin: survey
- exploration: 93.3 bits saved, p = 3.51e-51
- held-out: 33.1 bits saved, z = 6.80, p = 1.04e-11 (threshold 3.33e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

The same g1-g3 link appears when g1 is the column shuffled. After sorting by g3, the real g1 compresses better than a shuffled g1. This confirms that the link is between these two columns. This held on the held-out data.

- origin: focused
- exploration: 94.5 bits saved, p = 3.66e-37
- held-out: 32.4 bits saved, z = 5.58, p = 2.45e-08 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
