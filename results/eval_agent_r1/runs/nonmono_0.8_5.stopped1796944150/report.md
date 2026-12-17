# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one clear pattern is a link between g1 and g3, seen in both directions and holding on held-out data. The cluster result probably comes from the same link. I found no reliable structure involving logn, cat, int or g2, and none in row order. A g2 link to g1 and g3 together did not hold up on held-out data. The form of the g1–g3 link (linear or not) was not determined.

## Confirmed (4)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than shuffled copies, so g3 is linked to the other columns, mainly g1.

- origin: survey
- exploration: 278.0 bits saved, p = 2.48e-33
- held-out: 66.2 bits saved, z = 4.12, p = 3.73e-05 (threshold 1.67e-03)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

With rows ordered by g1, g3 is more predictable than when g1 is shuffled: g1 and g3 are linked.

- origin: survey
- exploration: 170.3 bits saved, p = 1.28e-119
- held-out: 31.4 bits saved, z = 6.20, p = 5.47e-10 (threshold 1.67e-03)

### S26: cluster(k=4,keep=['logn', 'int', 'g1'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by similarity in cat, g2 and g3 gives groups that compress better in logn, int and g1. This is probably driven by the g3–g1 link, not by cat or g2.

- origin: survey
- exploration: 92.7 bits saved, p = 1.01e-07
- held-out: 52.6 bits saved, z = 4.27, p = 1.96e-05 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows ordered by g3, g1 is more predictable than when g3 is shuffled. This confirms the g1–g3 link from the other direction.

- origin: focused
- exploration: 201.9 bits saved, p = 1.06e-209
- held-out: 83.8 bits saved, z = 16.63, p = 4.18e-62 (threshold 1.67e-03)

## Failed confirmation (2)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.08e-02)
- F29: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_columns(cols=['g3', 'g2']) (held-out p = 9.07e-03)
