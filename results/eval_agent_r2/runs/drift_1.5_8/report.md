# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's one confirmed structure is order dependence in g3: its values follow the row order rather than being independent draws. The other columns (g1, g2, logn, int, cat) showed no order structure. The tests found no confirmed links between columns, though they were limited in scope. The kind of order dependence in g3 was not characterised.

## Confirmed (2)

### S1: identity | permute_rows

The table's rows are not in an arbitrary order. Shuffling whole rows makes it compress worse, so neighbouring rows resemble each other. The follow-up tests trace this to a single column, g3.

- origin: survey
- exploration: 190.3 bits saved, p = 3.21e-11
- held-out: 81.9 bits saved, z = 4.34, p = 1.40e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column, taken alone, has order structure: neighbouring values are related, as in a slow drift or autocorrelation, and shuffling the rows destroys that. This held on the held-out data. The tests did not say whether it is drift or short-range autocorrelation.

- origin: focused
- exploration: 122.4 bits saved, p = 9.70e-71
- held-out: 33.2 bits saved, z = 6.44, p = 1.18e-10 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
