# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Only one pattern was confirmed: g1 and g3 are linked. Two other candidates did not hold on the held-out data. These were the g3-to-g1 sort test and the test of g1 and g2 together against g3. So the g2 dependence is not established. The int, cat and logn columns and the row order showed nothing. The shape of the g1-g3 link was not characterised.

## Confirmed (1)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Rows sorted by g1 show a smoother, more compressible g3 than shuffled copies do. This means g1 and g3 are linked, and it held on the held-out data. The test does not say whether the link is linear or what shape it has.

- origin: focused
- exploration: 31.3 bits saved, p = 2.70e-06
- held-out: 23.6 bits saved, z = 4.22, p = 2.46e-05 (threshold 3.33e-03)

## Failed confirmation (2)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.31e-01)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2']) (held-out p = 3.98e-01)
