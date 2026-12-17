# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: row-order structure in g3. The whole-table row-order result was traced to this column. It held on the held-out part. Tested on their own, the other columns showed no row-order structure. The survey found no reliable links between the columns, such as cat or int with the continuous columns. Some suggestive results did not reach significance, and I cannot say whether they are real. I did not characterise the exact shape of the g3 pattern.

## Confirmed (2)

### S1: identity | permute_rows

The table's current row order is not random. Shuffling whole rows destroys something that helps compression, so neighbouring rows resemble each other. The follow-up tests trace this to a single column, g3. The finding held on the held-out part.

- origin: survey
- exploration: 273.3 bits saved, p = 1.97e-33
- held-out: 173.8 bits saved, z = 8.92, p = 4.61e-19 (threshold 5.00e-03)

### F31: select(cols=['g3']) | permute_rows

The g3 column on its own has strong order structure. Its values change gradually down the rows, as in a drift or an autocorrelated series, and are not independent draws. This was confirmed on the held-out part. This test does not say whether the pattern is a trend, a slow wave or a random walk.

- origin: focused
- exploration: 194.7 bits saved, p = 1.12e-197
- held-out: 84.1 bits saved, z = 13.37, p = 8.95e-41 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
