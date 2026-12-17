# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust relationship, between g1 and g3. It held on held-out data from both directions. The g2 link to g1 did not confirm. int, cat and logn showed no reliable links to anything. There was no clear evidence of structure in row order. The nature of the g1-g3 relationship (linear or not) was not established.

## Confirmed (4)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

When rows are ordered by g3, the table compresses better than when g3 is shuffled. So g3 is linked to the other columns, most likely g1.

- origin: survey
- exploration: 209.4 bits saved, p = 6.98e-15
- held-out: 67.7 bits saved, z = 3.58, p = 3.46e-04 (threshold 1.67e-03)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 makes g3 more predictable than a shuffled g1 does. g1 and g3 are linked.

- origin: survey
- exploration: 105.0 bits saved, p = 9.06e-78
- held-out: 19.4 bits saved, z = 3.52, p = 4.26e-04 (threshold 1.67e-03)

### F27: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1)

With rows ordered by g1, g3 and g2 together compress better than when g1 is shuffled. This is mostly the g1-g3 link. It does not show that g2 adds anything of its own.

- origin: focused
- exploration: 126.3 bits saved, p = 4.12e-70
- held-out: 17.7 bits saved, z = 4.30, p = 1.69e-05 (threshold 1.67e-03)

### F28: sort_by(bins=8,by=['g1'],keep=['g3']) | permute_column(col=g3)

The g1-g3 link also appears when g3 is the column shuffled and g1 is binned coarsely for sorting. The link does not depend on fine detail of g1 or on which of the two columns is shuffled.

- origin: focused
- exploration: 105.9 bits saved, p = 7.63e-72
- held-out: 20.1 bits saved, z = 3.52, p = 4.30e-04 (threshold 1.67e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 3.23e-03)
- S12: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 4.75e-02)
