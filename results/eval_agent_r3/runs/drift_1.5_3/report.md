# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is order dependence in g3: values near each other in the row order are similar. The other columns (g1, g2, logn, int, cat) showed no reliable row-order structure. The survey and focused tests found no reliable links between columns. The tests did not identify the exact form of the g3 dependence, such as drift or autocorrelation. They also cannot rule out weak effects that were too small to detect.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows. Neighbouring rows are therefore related, so the data is not i.i.d. along the row order. The follow-up tests locate this effect in a single column, g3.

- origin: survey
- exploration: 184.8 bits saved, p = 1.81e-09
- held-out: 114.5 bits saved, z = 7.38, p = 1.62e-13 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is more compressible in its given order than when shuffled. Nearby values of g3 resemble each other, which looks like slow drift or serial dependence. The effect held on the held-out data.

- origin: focused
- exploration: 92.7 bits saved, p = 4.54e-43
- held-out: 38.1 bits saved, z = 6.82, p = 8.95e-12 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
