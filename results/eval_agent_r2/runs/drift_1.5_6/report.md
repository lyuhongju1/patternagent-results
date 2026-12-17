# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's one confirmed pattern is sequential structure in g3: its values depend on their neighbours in row order. The table-wide row-order result comes from this column. No links between columns were found, and there was no order structure in the other columns. The tests did not characterise the form of the g3 dependence, such as drift, autocorrelation or regimes.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with whole rows shuffled, so the row order carries structure. The follow-up single-column tests locate it in g3.

- origin: survey
- exploration: 170.8 bits saved, p = 7.51e-10
- held-out: 88.1 bits saved, z = 4.46, p = 8.02e-06 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own compresses much better in its given order than when shuffled. Neighbouring values are related, as with a slow drift or serial correlation. This held on the held-out data. The other columns showed no such order effect.

- origin: focused
- exploration: 113.7 bits saved, p = 3.01e-88
- held-out: 49.2 bits saved, z = 7.68, p = 1.65e-14 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
