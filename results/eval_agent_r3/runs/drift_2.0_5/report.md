# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is row-order dependence in g3, where nearby rows have similar values. No other column showed order structure on its own. The links between columns that the survey looked at were weak and did not pass the multiple-testing bar. The tests did not determine the exact form of the g3 dependence (drift, autocorrelation or regimes), and they do not rule out weak cross-column links.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole is not in random row order. Shuffling whole rows makes it compress noticeably worse, so neighbouring rows are related. This held on the held-out part. The follow-up tests show that this comes almost entirely from one column, g3.

- origin: survey
- exploration: 273.3 bits saved, p = 1.97e-33
- held-out: 173.8 bits saved, z = 8.92, p = 4.61e-19 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has strong order structure. Its values change gradually from row to row, as with a slow drift or serial correlation, rather than being independent draws. This held on the held-out part. The data does not say which form of order dependence it is.

- origin: focused
- exploration: 194.7 bits saved, p = 1.12e-197
- held-out: 84.1 bits saved, z = 13.37, p = 8.95e-41 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
