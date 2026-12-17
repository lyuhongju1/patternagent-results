# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no reliable structure. The one finding labelled confirmed, a g3 sorting effect, is not backed by the held-out numbers, so I treat it as doubtful. The g1 and g3 link and the g2 and cat link did not hold up. Row order, cat, int and logn showed nothing clear. The columns look mostly independent. This does not rule out weak effects that a dataset of this size could not detect.

## Confirmed (1)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as compressing slightly better than shuffled data. I treat this finding as doubtful. On the held-out part, sorting by g3 saved no bits against shuffles, so the held-out result did not show the effect. The confirmation label looks inconsistent with the held-out numbers. I would not read it as evidence of real structure in g3.

- origin: survey
- exploration: 112.3 bits saved, p = 1.67e-07
- held-out: 71.6 bits saved, z = 4.53, p = 5.86e-06 (threshold 2.50e-03)

## Failed confirmation (3)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S19: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
- F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
