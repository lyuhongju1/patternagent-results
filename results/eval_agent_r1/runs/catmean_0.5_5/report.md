# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is that g3 depends on the category cat. Each category has its own typical g3 level. The clustering findings most likely reflect this same link, since g3 drives the groups. The data shows no row-order structure. Links of g2 and int to other columns were not detected. A link between g1 or logn and cat was not separated from g3. The broader clustering results on three columns did not hold up in held-out data.

## Confirmed (4)

### S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are ordered by g3, the cat labels fall into runs instead of mixing at random. So g3 and cat are linked: different cat groups tend to have different g3 values.

- origin: survey
- exploration: 115.0 bits saved, p = 1.05e-159
- held-out: 16.2 bits saved, z = 3.76, p = 1.72e-04 (threshold 1.43e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3)

When rows are grouped by cat, g3 is more predictable than when g3 is shuffled. Each cat level has its own typical g3 range. This is the same link as the first finding, seen from the cat side.

- origin: focused
- exploration: 88.8 bits saved, p = 9.06e-50
- held-out: 25.4 bits saved, z = 4.92, p = 8.63e-07 (threshold 1.43e-03)

### F28: cluster(k=2,keep=['cat'],on=['g3', 'logn']) | permute_columns(cols=['g3', 'logn'])

Splitting rows into two groups using g3 and logn gives groups that differ in their cat make-up. This agrees with the g3–cat link. It does not show that logn adds anything of its own.

- origin: focused
- exploration: 64.3 bits saved, p = 6.82e-64
- held-out: 18.2 bits saved, z = 4.85, p = 1.25e-06 (threshold 1.43e-03)

### F29: cluster(k=2,keep=['cat'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

Splitting rows into two groups using g3 and g1 also gives groups that differ in their cat make-up. This agrees with the g3–cat link. It does not show that g1 adds anything of its own.

- origin: focused
- exploration: 57.0 bits saved, p = 3.29e-91
- held-out: 17.7 bits saved, z = 4.93, p = 8.08e-07 (threshold 1.43e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 4.28e-03)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 9.23e-02)
