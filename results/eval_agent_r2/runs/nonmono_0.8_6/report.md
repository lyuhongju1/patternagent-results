# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed relationship: g1 and g3 are linked. It was seen both ways, sorting by g3 and looking at g1, and sorting by g1 and looking at g3. It held on the held-out data. The g2–int hint and the standalone g3 sort did not hold up in the held-out data. I found no reliable links involving cat, logn or g2, and no reliable row-order structure. I tested only a few things, so weak effects could have been missed.

## Confirmed (3)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

When rows are ordered by g1, the table compresses better than it does after g1 is shuffled. This fits g1 being related to the other columns, which the next two findings point to as g3. It is a weaker, less specific result than those two.

- origin: survey
- exploration: 207.4 bits saved, p = 9.17e-23
- held-out: 93.7 bits saved, z = 3.18, p = 1.45e-03 (threshold 2.00e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows sorted by g3, the neighbouring g1 values are much more predictable than after g3 is shuffled. So g1 and g3 are linked.

- origin: survey
- exploration: 231.5 bits saved, p < 1e-300
- held-out: 103.7 bits saved, z = 20.64, p = 1.26e-94 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

With rows sorted by g1, g3 changes smoothly along the order, and this disappears when g1 is shuffled. This confirms the g1–g3 link from the other direction.

- origin: focused
- exploration: 160.4 bits saved, p = 1.37e-129
- held-out: 25.9 bits saved, z = 4.68, p = 2.82e-06 (threshold 2.00e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S13: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
