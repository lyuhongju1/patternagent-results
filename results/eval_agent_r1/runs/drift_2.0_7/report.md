# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 depends on row order, and the whole-table order signal comes from it. The other columns (g1, g2, int, cat, logn) showed no reliable order structure. No reliable links between columns were found. The tests did not characterise the exact form of the g3 dependence, such as a trend, a cycle or autocorrelation. Weak effects could be missed.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with rows shuffled, so the order of rows carries structure. The single-column tests show this comes from the g3 column.

- origin: survey
- exploration: 296.3 bits saved, p = 2.35e-32
- held-out: 160.5 bits saved, z = 5.44, p = 5.36e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has structure along the row order. Neighbouring values are related, as in a slow drift or autocorrelation, rather than being independent draws. This held on the held-out part of the data.

- origin: focused
- exploration: 211.5 bits saved, p = 5.28e-186
- held-out: 55.7 bits saved, z = 9.97, p = 1.97e-23 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
