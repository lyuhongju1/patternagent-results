# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is row-order dependence, mainly in g3, which shows smooth or autocorrelated behaviour along the rows. The table-wide order effect is probably explained by g3. g2 showed a weaker order effect that was not confirmed. No links between columns were found, and no group effects of cat or int. The other columns look like independent noise with respect to row order. This does not establish the exact form of the g3 dependence, such as drift versus autocorrelation.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than when whole rows are shuffled. So the order of the rows carries structure. The column-by-column tests point mainly to g3 as the source.

- origin: survey
- exploration: 101.5 bits saved, p = 5.09e-09
- held-out: 57.1 bits saved, z = 3.95, p = 7.83e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own compresses better in its given order than when shuffled. Neighbouring values are related, which suggests a slow drift or autocorrelation along the rows. The result held on the held-out part of the data.

- origin: focused
- exploration: 108.1 bits saved, p = 2.43e-68
- held-out: 41.9 bits saved, z = 8.17, p = 3.21e-16 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
