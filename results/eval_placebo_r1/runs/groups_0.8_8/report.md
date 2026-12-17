# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no strong, reliable structure. The two flagged results are weak and held up poorly on held-out data. The columns look largely independent, with no clear row-order structure. The data does not show reliable links between the discrete and continuous columns, though small effects could be missed.

## Confirmed (2)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as compressing better than shuffled data. The held-out part did not show the same gain, so I regard this as weak and probably spurious.

- origin: survey
- exploration: 209.4 bits saved, p = 6.98e-15
- held-out: 67.7 bits saved, z = 3.58, p = 3.46e-04 (threshold 2.50e-03)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 and keeping g3 showed only a slight gain on the held-out part. It is a very weak link between g1 and g3 at best, and I would not rely on it.

- origin: survey
- exploration: 105.0 bits saved, p = 9.06e-78
- held-out: 19.4 bits saved, z = 3.52, p = 4.26e-04 (threshold 2.50e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 3.23e-03)
- S12: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 4.75e-02)
