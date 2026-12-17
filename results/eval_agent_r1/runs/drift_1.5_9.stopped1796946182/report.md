# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows row-order structure, driven mainly by g3, which behaves like a smooth or serially correlated series. It does not show reliable links between columns or group effects of the categorical or integer columns. The other columns, including g2 (weak order signal that was not carried to confirmation), show no confirmed structure. The tests cannot say what form the g3 dependence takes.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with rows shuffled, so neighbouring rows are related. Follow-up single-column tests point to the g3 column as the main source of this order structure.

- origin: survey
- exploration: 101.5 bits saved, p = 5.09e-09
- held-out: 57.1 bits saved, z = 3.95, p = 7.83e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is not random along the row order. Neighbouring values resemble each other, as with a slowly drifting or serially correlated series. This held on the held-out data.

- origin: focused
- exploration: 108.1 bits saved, p = 2.43e-68
- held-out: 41.9 bits saved, z = 8.17, p = 3.21e-16 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
