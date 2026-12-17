# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is row-order structure in g3, which held on held-out data. The whole-table row-order result did not confirm on its own. That is consistent with the signal coming from g3 alone. No reliable links between columns or order structure in the other columns were found. Weaker hints in the survey did not reach significance.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column depends on row order. Neighbouring rows have related values, which looks like a slow drift or autocorrelation. Shuffling the rows destroys this, and the pattern held up on the held-out part of the data. No other column showed it.

- origin: focused
- exploration: 236.5 bits saved, p < 1e-300
- held-out: 82.9 bits saved, z = 18.20, p = 4.86e-74 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 2.68e-01)
