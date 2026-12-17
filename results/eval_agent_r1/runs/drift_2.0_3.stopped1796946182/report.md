# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is serial dependence in g3 along the row order. No reliable links between columns were found. The other columns showed no confirmed row-order structure. cat and int were only weakly suggestive and were not confirmed. This does not show what kind of serial pattern g3 has, such as a trend, a cycle, or autocorrelation, because only the presence of order structure was tested.

## Confirmed (2)

### S1: identity | permute_rows

The order of the rows in the table is not random. Shuffling whole rows makes the table compress worse, so neighbouring rows resemble each other. The follow-up tests trace this to a single column, g3.

- origin: survey
- exploration: 268.9 bits saved, p = 2.56e-24
- held-out: 106.7 bits saved, z = 5.34, p = 9.23e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has strong row-order structure: values near each other in the table are similar, as with a slow drift or serial dependence. This holds on the held-out part of the data. It accounts for the whole-table row-order result.

- origin: focused
- exploration: 219.5 bits saved, p < 1e-300
- held-out: 85.1 bits saved, z = 17.86, p = 2.30e-71 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
