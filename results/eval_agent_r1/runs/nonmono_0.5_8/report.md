# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g3 and g1 are linked, and this held up on held-out data. The link is probably smooth. The data show no reliable structure in cat, int, logn or g2, and no row-order effect. The reverse-direction check (sorting by g1) did not hold up on held-out data. The size of the g3–g1 effect is less certain than its existence.

## Confirmed (2)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than it does when g3 is shuffled. So g3 is linked to at least one other column. The held-out data showed the same effect.

- origin: survey
- exploration: 151.6 bits saved, p = 4.28e-09
- held-out: 55.8 bits saved, z = 3.40, p = 6.85e-04 (threshold 2.50e-03)

### F28: sort_by(bins=4,by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

When rows are ordered by g3, the g1 column becomes more compressible than when g1 is shuffled against g3. So g1 and g3 are related. The held-out data showed the same effect, though a smaller one.

- origin: focused
- exploration: 97.4 bits saved, p = 3.48e-51
- held-out: 16.4 bits saved, z = 3.26, p = 1.10e-03 (threshold 2.50e-03)

## Failed confirmation (2)

- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.28e-03)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
