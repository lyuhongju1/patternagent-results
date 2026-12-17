# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 has row-order structure, such as slow drift or autocorrelation, and this accounts for the whole-table row-order result. No other column showed reliable order structure. logn was only marginal and was not confirmed. The tests found no confirmed links between columns, or between columns and the int and cat groupings. This does not rule out weak links that these tests were too small to detect.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows resemble each other. The follow-up single-column tests trace this to one column, g3.

- origin: survey
- exploration: 296.3 bits saved, p = 2.35e-32
- held-out: 160.5 bits saved, z = 5.44, p = 5.36e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is ordered along the rows: its values drift or persist from one row to the next instead of behaving like independent draws. Shuffling the row order removes this. It held on the held-out part.

- origin: focused
- exploration: 211.5 bits saved, p = 5.28e-186
- held-out: 55.7 bits saved, z = 9.97, p = 1.97e-23 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
