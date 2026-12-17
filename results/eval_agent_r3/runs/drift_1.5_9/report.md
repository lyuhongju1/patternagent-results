# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is order dependence along the rows, and it comes mainly from g3. The survey found no reliable links between columns, and no other single column showed confirmed order structure. g2 gave a weaker hint in exploration that was not confirmed. This says nothing about the exact form of the g3 dependence, such as trend versus short-range correlation.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up single-column tests point to one column, g3, as the main source of this order dependence.

- origin: survey
- exploration: 101.5 bits saved, p = 5.09e-09
- held-out: 57.1 bits saved, z = 3.95, p = 7.83e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has structure along the row order, such as slow drift or correlation between neighbouring values. Shuffling its rows destroys this, and the effect held on the held-out data.

- origin: focused
- exploration: 108.1 bits saved, p = 2.43e-68
- held-out: 41.9 bits saved, z = 8.17, p = 3.21e-16 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
