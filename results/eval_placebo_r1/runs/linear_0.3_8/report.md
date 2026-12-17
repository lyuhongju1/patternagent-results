# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no clear structure. The two flagged findings are weak, and the held-out results give no solid support for either. The targeted follow-ups on g2, logn and cat also found nothing. The data look close to independent columns with no row-order structure. This cannot rule out small effects that the tests were too weak to detect.

## Confirmed (2)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

Sorting the table by g1 and compressing it was flagged as a link between g1 and the other columns. The evidence is weak. In the exploration part the sorted table did not compress better than the shuffles, and in the held-out part the gain was small and not clearly beyond chance. I would not read this as a real dependence of the other columns on g1.

- origin: survey
- exploration: 91.8 bits saved, p = 6.11e-05
- held-out: 74.2 bits saved, z = 4.29, p = 1.79e-05 (threshold 5.00e-03)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking at g1 was flagged as a possible link between g3 and g1. The held-out part showed no compression gain over the shuffles, so this does not support a real relationship between g3 and g1. It is most likely a chance result.

- origin: survey
- exploration: 48.1 bits saved, p = 1.64e-11
- held-out: 36.3 bits saved, z = 7.40, p = 1.37e-13 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
