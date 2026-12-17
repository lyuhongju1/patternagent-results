# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is order structure in g3: its values depend on neighbouring rows. The whole-table row-order result is explained by it. The survey and focused tests found no robust links between columns. g1, g2 and logn showed no order structure. cat and int had weak signals that did not survive correction. I did not characterise the exact form of the g3 dependence.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its original row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests show this comes from a single column, g3.

- origin: survey
- exploration: 268.9 bits saved, p = 2.56e-24
- held-out: 106.7 bits saved, z = 5.34, p = 9.23e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own compresses much better in its original order than when its rows are shuffled. Its values change gradually along the rows, like a drift or serial dependence, rather than being independent draws. The result held on the held-out part.

- origin: focused
- exploration: 219.5 bits saved, p < 1e-300
- held-out: 85.1 bits saved, z = 17.86, p = 2.30e-71 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
