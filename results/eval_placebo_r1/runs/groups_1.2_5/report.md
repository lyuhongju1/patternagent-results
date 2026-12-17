# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no clear, robust structure. The confirmed items are weak or marginal. One of them has negative bits saved, and the others have small gains with weak held-out significance. They are most likely noise or scoring artifacts. Hints of links between g1, g2 and g3 are not convincing. I found no reliable dependence of the numeric columns on cat, int or logn, and no row-order structure. A few targeted tests did not change this.

## Confirmed (4)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 made the table compress slightly better than it did after g2 was shuffled. The effect is weak, and it should be read cautiously. It may only reflect g2's wide, heavy-tailed value distribution.

- origin: survey
- exploration: 394.9 bits saved, p = 2.42e-75
- held-out: 113.0 bits saved, z = 3.85, p = 1.20e-04 (threshold 1.67e-03)

### S9: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 and keeping g1 gave a small compression gain over shuffling g3. This hints at a weak link between g3 and g1. It is marginal, and the exploration part showed no gain.

- origin: survey
- exploration: 143.2 bits saved, p = 4.74e-106
- held-out: 54.8 bits saved, z = 10.12, p = 4.53e-24 (threshold 1.67e-03)

### S11: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Ordering by g3 and keeping g2 was flagged as confirmed. However, the compression gain was negative in both the exploration and held-out parts, so the data compressed slightly worse than the shuffles. This does not show a usable pattern between g3 and g2. It is probably an artifact of how the test is scored.

- origin: survey
- exploration: 230.3 bits saved, p < 1e-300
- held-out: 94.1 bits saved, z = 16.95, p = 1.77e-64 (threshold 1.67e-03)

### S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

Ordering by g1 and keeping g2 showed a small gain in the held-out part. The exploration part showed a loss, and the held-out significance was weak. There is no reliable link between g1 and g2.

- origin: survey
- exploration: 116.9 bits saved, p = 2.27e-87
- held-out: 24.8 bits saved, z = 3.93, p = 8.37e-05 (threshold 1.67e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.07e-03)
- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
