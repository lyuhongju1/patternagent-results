# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a strong link between g1 and g3. The links of g2 to g1 and g3 did not hold on the held-out data. logn, int, cat and row order showed no pattern. The data does not support any claim about the form of the g1–g3 relationship beyond its existence.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table compress better than when g3 is shuffled. g3 is therefore tied to the other columns, with g1 the clearest partner.

- origin: survey
- exploration: 480.6 bits saved, p = 3.41e-88
- held-out: 111.6 bits saved, z = 9.33, p = 1.01e-20 (threshold 1.11e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the table compress better than when g1 is shuffled. g1 is therefore tied to the other columns, with g3 the clearest partner.

- origin: survey
- exploration: 457.4 bits saved, p = 6.94e-92
- held-out: 199.5 bits saved, z = 12.32, p = 7.11e-35 (threshold 1.11e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, g1 becomes much more predictable than when g3 is shuffled. g1 and g3 are strongly linked, and the link held on the held-out data.

- origin: survey
- exploration: 371.6 bits saved, p < 1e-300
- held-out: 116.0 bits saved, z = 19.32, p = 3.32e-83 (threshold 1.11e-03)

## Failed confirmation (6)

- S5: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 1.52e-03)
- S10: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 5.85e-01)
- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 3.37e-01)
- S26: cluster(k=4,keep=['g3', 'int', 'g1'],on=['logn', 'g2', 'cat']) | permute_columns(cols=['logn', 'g2', 'cat']) (held-out p = 1.15e-02)
- F27: sort_by(bins=6,by=['g1', 'g3'],keep=['g2']) | permute_column(col=g2) (held-out p = 2.15e-01)
- F28: sort_by(bins=6,by=['g3', 'g1'],keep=['g2']) | permute_column(col=g2) (held-out p = 1.59e-03)
