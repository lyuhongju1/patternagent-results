# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is order dependence in g3 along the rows. The whole-table row-order signal did not replicate on its own. It was probably just the g3 effect diluted among the other columns. The data showed no confirmed links between columns and no order structure in the other columns. Untested possibilities include weak links that this test budget could not detect.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring rows have similar values, as with a slow drift or serial correlation, so the column compresses better in its original order than when its rows are shuffled. The result held on the held-out data. No other single column showed this.

- origin: focused
- exploration: 129.7 bits saved, p = 1.61e-80
- held-out: 46.7 bits saved, z = 8.41, p = 4.20e-17 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 7.38e-01)
