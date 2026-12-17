# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a strong dependence between g3 and g1. A joint g1 and g2 dependence on g3 was also confirmed, but it is probably driven by g1. g2's own links to g1 or g3 did not hold on held-out data. logn, int and cat showed no links to anything, and row order showed no structure. The tests do not say whether the g3–g1 relationship is linear or what shape it takes.

## Confirmed (4)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is therefore linked to the other columns. The held-out part shows the same thing.

- origin: survey
- exploration: 480.6 bits saved, p = 3.41e-88
- held-out: 111.6 bits saved, z = 9.33, p = 1.01e-20 (threshold 1.11e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. g1 is therefore linked to the other columns, most plausibly g3. The held-out part shows the same thing.

- origin: survey
- exploration: 457.4 bits saved, p = 6.94e-92
- held-out: 199.5 bits saved, z = 12.32, p = 7.11e-35 (threshold 1.11e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes much more predictable. The two columns share a strong dependence, and it held on new data.

- origin: survey
- exploration: 371.6 bits saved, p < 1e-300
- held-out: 116.0 bits saved, z = 19.32, p = 3.32e-83 (threshold 1.11e-03)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

With rows ordered by g3, g1 and g2 together compress better than when their rows are shuffled together, so they depend on g3. The held-out part agrees. The test cannot separate the g1 and g2 contributions, and g1 is the likely driver.

- origin: focused
- exploration: 305.3 bits saved, p < 1e-300
- held-out: 55.8 bits saved, z = 9.69, p = 3.26e-22 (threshold 1.11e-03)

## Failed confirmation (5)

- S5: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 1.52e-03)
- S10: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 5.85e-01)
- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 3.37e-01)
- S26: cluster(k=4,keep=['g3', 'int', 'g1'],on=['logn', 'g2', 'cat']) | permute_columns(cols=['logn', 'g2', 'cat']) (held-out p = 1.15e-02)
- F28: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g2) (held-out p = 2.77e-01)
