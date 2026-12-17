# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a clear, replicated link between g1 and g3. It did not confirm any reliable link of g2, int, logn or cat to the other columns, or any row-order structure. Those may be absent, or too weak to detect here. The form of the g1–g3 link, linear or not, was not determined.

## Confirmed (3)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than it does after shuffling g3. The gain probably comes from g3's link to g1, which this test doesn't isolate.

- origin: survey
- exploration: 209.4 bits saved, p = 6.98e-15
- held-out: 67.7 bits saved, z = 3.58, p = 3.46e-04 (threshold 1.67e-03)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes smoother and compresses better than when g1 is shuffled. So g1 and g3 are linked.

- origin: survey
- exploration: 105.0 bits saved, p = 9.06e-78
- held-out: 19.4 bits saved, z = 3.52, p = 4.26e-04 (threshold 1.67e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 column compresses better than when g3 is shuffled. This confirms the g1–g3 link from the other direction.

- origin: focused
- exploration: 96.6 bits saved, p = 2.13e-76
- held-out: 18.5 bits saved, z = 3.97, p = 7.10e-05 (threshold 1.67e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 3.23e-03)
- S12: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 4.75e-02)
- F27: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_columns(cols=['g3', 'g2']) (held-out p = 3.84e-03)
