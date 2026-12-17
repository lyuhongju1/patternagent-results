# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows little reliable structure. The columns look largely independent, and row order carries nothing. The three confirmed results all involve ordering by g3, and their held-out support was weak or inconsistent, so they should be read as tentative. The data does not show a convincing link between cat and the continuous columns, or between int and logn. Row-order structure is also absent.

## Confirmed (3)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as a pattern, but the compression gain was weak and was not clearly different from the shuffles. It looks like a marginal result, and I would not treat it as strong evidence of real structure in g3.

- origin: survey
- exploration: 152.3 bits saved, p = 1.17e-10
- held-out: 83.3 bits saved, z = 4.28, p = 1.85e-05 (threshold 3.33e-03)

### S20: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking at g1 was flagged, but on held-out data the gain went away. This is weak evidence at best that g3 is linked to g1.

- origin: survey
- exploration: 93.3 bits saved, p = 3.51e-51
- held-out: 33.1 bits saved, z = 6.80, p = 1.04e-11 (threshold 3.33e-03)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3)

Sorting by g3 and looking at g1 and g2 together gave a small gain that was not clearly separable from chance on held-out data. Any link between g3 and the other two continuous columns is at most tentative.

- origin: focused
- exploration: 73.3 bits saved, p = 7.56e-34
- held-out: 21.3 bits saved, z = 3.62, p = 2.96e-04 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
