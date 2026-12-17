# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Only g3 shows a confirmed pattern: it depends on row order. The whole-table row-order signal did not hold on held-out data. It was probably this same g3 effect, diluted across the other columns. No links between columns were found, and the other columns looked order-free and unrelated to each other. This does not rule out weak links that the tests were too small to detect.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring rows have similar g3 values, as in a slow drift or autocorrelation, rather than independent draws. Shuffling the rows destroys this, and it held up on the held-out part of the data. No other column showed this.

- origin: focused
- exploration: 129.7 bits saved, p = 1.61e-80
- held-out: 46.7 bits saved, z = 8.41, p = 4.20e-17 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 7.38e-01)
