# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a link between g1 and g3. The reverse direction (sorting by g1) did not replicate. No reliable links were found for g2, cat, logn or int, and no row-order structure. The form of the g1-g3 relation was not characterised.

## Confirmed (2)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than when g3 is shuffled. Values of g3 are tied to the other columns, most clearly g1. This held on the held-out data.

- origin: survey
- exploration: 112.3 bits saved, p = 1.67e-07
- held-out: 71.6 bits saved, z = 4.53, p = 5.86e-06 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

When rows are sorted by g3, g1 follows a smooth pattern along that ordering. Shuffling g1 destroys this. So g1 and g3 are linked, and the link replicated on held-out data.

- origin: focused
- exploration: 80.0 bits saved, p = 9.55e-40
- held-out: 58.5 bits saved, z = 11.61, p = 3.47e-31 (threshold 2.00e-03)

## Failed confirmation (3)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S19: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
