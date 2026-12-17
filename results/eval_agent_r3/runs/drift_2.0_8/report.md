# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is sequential dependence in g3 along the row order. The other columns showed no row-order structure. No cross-column links were confirmed. A weak cat-to-logn hint did not pass the multiple-testing threshold. I did not distinguish drift from autocorrelation in g3.

## Confirmed (2)

### S1: identity | permute_rows

The table's row order is not random: the rows compress better in their given order than after shuffling whole rows. Later tests trace this to a single column, g3. It held on the held-out part.

- origin: survey
- exploration: 202.2 bits saved, p = 7.36e-16
- held-out: 72.8 bits saved, z = 3.76, p = 1.67e-04 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has strong order structure: neighbouring rows have related values, as in a drift or autocorrelated series. Shuffling its rows destroys this. It held on the held-out part.

- origin: focused
- exploration: 182.7 bits saved, p = 6.71e-183
- held-out: 76.0 bits saved, z = 13.28, p = 2.87e-40 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
