# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The only confirmed structure is order dependence in g3, where values vary smoothly along the row order. No order structure was found in the other columns, and no links between columns were confirmed. The weak cluster hint did not survive correction. The data is otherwise consistent with independent noise.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole is not in random row order: it compresses better in its given order than when whole rows are shuffled. Follow-up tests on single columns trace this to the g3 column.

- origin: survey
- exploration: 303.2 bits saved, p = 5.16e-28
- held-out: 121.0 bits saved, z = 7.02, p = 2.17e-12 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has strong order structure. Neighbouring rows have similar values, as in a slow drift or a strongly autocorrelated series. It held up on the held-out part of the data.

- origin: focused
- exploration: 214.5 bits saved, p = 1.59e-219
- held-out: 75.6 bits saved, z = 15.09, p = 1.89e-51 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
