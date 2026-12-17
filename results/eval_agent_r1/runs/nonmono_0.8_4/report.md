# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one reliable pattern is a dependence between g1 and g3. It held on held-out data from both directions. The other columns (cat, int, logn, g2) showed no reliable links to anything and no row-order structure. The g1-only sort result did not replicate. I did not work out the form of the g1-g3 link, for example whether it is linear or a change in spread.

## Confirmed (3)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than it does with g3 shuffled. So g3 is related to at least one other column. The survey and the other confirmed findings point to g1 as that column.

- origin: survey
- exploration: 151.7 bits saved, p = 1.53e-29
- held-out: 84.2 bits saved, z = 5.69, p = 1.26e-08 (threshold 2.50e-03)

### S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking only at g1 gives a clear compression gain over shuffling g3. This shows that g1 depends on g3. It held on the held-out data.

- origin: survey
- exploration: 241.3 bits saved, p < 1e-300
- held-out: 92.2 bits saved, z = 16.10, p = 2.49e-58 (threshold 2.50e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 and looking only at g3 gives a gain over shuffling g1. This confirms the g1-g3 link from the other side. The effect is smaller on held-out data but still clear.

- origin: focused
- exploration: 171.8 bits saved, p = 1.35e-124
- held-out: 31.5 bits saved, z = 5.19, p = 2.13e-07 (threshold 2.50e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.62e-01)
