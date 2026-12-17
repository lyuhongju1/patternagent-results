# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is row-order dependence, and it comes from g3. Its values are serially dependent. The other columns showed no row-order structure on their own. No cross-column links were confirmed. The weak hint of a link between cat and g2 did not survive the multiple-testing correction. The shape of g3's dependence, such as drift or short-range autocorrelation, was not tested.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after whole rows are shuffled. So neighbouring rows resemble each other. The single-column follow-up points to g3 as the source.

- origin: survey
- exploration: 118.3 bits saved, p = 1.42e-05
- held-out: 72.1 bits saved, z = 4.32, p = 1.57e-05 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own has order structure. Its values change gradually or in runs down the rows, as with drift or autocorrelation, and are not independent draws. This held on the held-out data too. It accounts for the whole-table row-order effect.

- origin: focused
- exploration: 101.3 bits saved, p = 7.95e-43
- held-out: 56.5 bits saved, z = 9.64, p = 5.19e-22 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
