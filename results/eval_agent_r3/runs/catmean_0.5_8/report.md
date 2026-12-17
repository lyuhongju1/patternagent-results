# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g3 is linked to cat, and the held-out data confirmed this. A joint link with g1 was also confirmed, but it may be due to cat alone. The reverse view, sorting by cat and keeping g3, and the cluster test did not hold up on held-out data. I found no confirmed structure in g2, logn, int or the row order. The data does not show whether the link is a mean shift or a variance difference.

## Confirmed (3)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is therefore linked to other columns, so the other columns change in an orderly way along g3.

- origin: survey
- exploration: 130.4 bits saved, p = 2.16e-18
- held-out: 103.4 bits saved, z = 6.84, p = 7.86e-12 (threshold 2.00e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are sorted by g3, the cat labels fall into runs. Cat level depends on the value of g3. Cat is not independent of g3.

- origin: survey
- exploration: 142.3 bits saved, p = 4.54e-281
- held-out: 52.1 bits saved, z = 15.75, p = 7.13e-56 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['cat', 'g1']) | permute_columns(cols=['cat', 'g1'])

When rows are sorted by g3, cat and g1 together compress better than when they are shuffled as a pair. Part of this is the cat link to g3. This test cannot separate a separate g1 link from the cat link.

- origin: focused
- exploration: 227.7 bits saved, p = 2.27e-73
- held-out: 97.1 bits saved, z = 8.92, p = 4.62e-19 (threshold 2.00e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'logn', 'cat'],on=['g1', 'g3', 'int']) | permute_columns(cols=['g1', 'g3', 'int']) (held-out p = 6.15e-02)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 6.15e-02)
