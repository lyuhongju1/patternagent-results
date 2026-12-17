# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows little reliable structure. The columns look mostly independent and the row order looks random. The three confirmed results are weak: held-out gains were small, absent or in the wrong direction. The most plausible hint is a slight link between category and the other columns, especially g3. Links between g2, g3 and logn or int did not replicate. No strong claim is supported.

## Confirmed (3)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category and compressing the table did slightly better than the same sort after shuffling the category column. This suggests the category column is linked to the other columns. The effect is small, and the held-out part showed it only weakly, so treat it as tentative.

- origin: survey
- exploration: 87.9 bits saved, p = 1.11e-09
- held-out: 63.4 bits saved, z = 4.86, p = 1.18e-06 (threshold 3.33e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as compressing better than the shuffled version. The held-out part did not show a gain in the same direction, so this looks like a weak or chance result and not a dependable link between g3 and the other columns.

- origin: survey
- exploration: 100.6 bits saved, p = 3.46e-08
- held-out: 112.0 bits saved, z = 6.84, p = 7.86e-12 (threshold 3.33e-03)

### S9: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Sorting by category and keeping only g3 gave a tiny gain over shuffling the category column, which hints at a slight link between category and g3. The gain was small in the exploration part and small in the held-out part, so the evidence is weak.

- origin: survey
- exploration: 108.5 bits saved, p = 3.02e-50
- held-out: 77.9 bits saved, z = 15.08, p = 2.05e-51 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
