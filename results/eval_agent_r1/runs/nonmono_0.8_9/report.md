# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is one relationship between g1 and g3, seen from both sort directions and with different shuffles. The single-column order tests (S2, S4) did not hold on the held-out part. They were likely just the same g1-g3 link seen through the sort. The data shows no confirmed structure involving g2, cat, int or logn, and no confirmed row-order structure. The tests did not establish the exact form of the g1-g3 link, for example whether it is linear or curved.

## Confirmed (3)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes more compressible than it is after g1 is shuffled. g3 therefore depends on g1.

- origin: survey
- exploration: 209.7 bits saved, p = 1.29e-216
- held-out: 31.2 bits saved, z = 5.32, p = 1.06e-07 (threshold 2.00e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

When rows are ordered by g3, the g1 column lines up in a smooth, compressible way, which a shuffled g1 does not. This confirms the g1-g3 link from the other direction.

- origin: focused
- exploration: 282.0 bits saved, p < 1e-300
- held-out: 77.7 bits saved, z = 14.25, p = 4.39e-46 (threshold 2.00e-03)

### F28: sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g3'])

When rows are ordered by g1, the g3 values follow a compressible pattern that shuffling the g3 column removes. This is the same g1-g3 relationship, checked with a different shuffle.

- origin: focused
- exploration: 210.3 bits saved, p = 1.70e-256
- held-out: 32.2 bits saved, z = 6.32, p = 2.60e-10 (threshold 2.00e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
