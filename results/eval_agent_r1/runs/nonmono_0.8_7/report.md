# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: g1 and g3 are linked, and the link appears whichever column is used to order the rows. The data does not show confirmed links from int, cat, g2 or logn to the other columns, or any structure in the row order. Single-column sort results were not confirmed on the held-out data. I did not test the shape of the g1-g3 link, so I can't say whether it is a straight line or a curve.

## Confirmed (3)

### S16: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes more compressible than it is after g1 is shuffled. g1 and g3 are therefore linked. This held on the held-out data.

- origin: survey
- exploration: 156.8 bits saved, p = 1.24e-121
- held-out: 61.0 bits saved, z = 4.14, p = 3.44e-05 (threshold 2.00e-03)

### F27: select(cols=['g1', 'g3']) > sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

Looking at g1 and g3 alone and ordering by g1, g3 follows g1 more closely than a shuffled g3 does. This confirms the g1-g3 link and held on the held-out data.

- origin: focused
- exploration: 157.2 bits saved, p = 4.66e-109
- held-out: 57.2 bits saved, z = 3.43, p = 6.09e-04 (threshold 2.00e-03)

### F28: select(cols=['g1', 'g3']) > sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

Ordering by g3 makes g1 compress better than a shuffled g1 does. The g1-g3 link therefore shows in both directions, and it held on the held-out data.

- origin: focused
- exploration: 234.0 bits saved, p < 1e-300
- held-out: 68.2 bits saved, z = 11.23, p = 2.85e-29 (threshold 2.00e-03)

## Failed confirmation (2)

- S3: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
