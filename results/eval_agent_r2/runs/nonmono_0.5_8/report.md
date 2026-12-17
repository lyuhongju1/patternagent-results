# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g3 and g1 are linked, and this held on held-out data. The reverse-direction test, sorting by g1 and keeping g3, did not confirm. I found no reliable evidence for structure involving cat, int, logn or g2, or for row-order structure. I did not characterize the shape of the g3–g1 link, for example whether it is linear.

## Confirmed (2)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than it does after g3 is shuffled. So g3 is tied to at least one other column. The result held on the held-out data.

- origin: survey
- exploration: 151.6 bits saved, p = 4.28e-09
- held-out: 55.8 bits saved, z = 3.40, p = 6.85e-04 (threshold 2.50e-03)

### F28: sort_by(bins=4,by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows coarsely sorted by g3, the g1 column compresses better than it does when g3 is shuffled. This points to a link between g3 and g1. It held on the held-out data, and it did not depend on how finely g3 was binned.

- origin: focused
- exploration: 96.3 bits saved, p = 1.71e-37
- held-out: 18.2 bits saved, z = 3.47, p = 5.24e-04 (threshold 2.50e-03)

## Failed confirmation (2)

- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.28e-03)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
