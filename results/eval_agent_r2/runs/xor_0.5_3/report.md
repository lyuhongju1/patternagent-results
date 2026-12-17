# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One confirmed pattern: g2 is linked to the joint g1–g3 position, found through a four-group clustering. The wider version that also used logn was not confirmed on held-out data. No link was found for cat, int or row order, and single-column sort tests showed nothing. The exact form of the g2 dependence (level or spread) was not determined.

## Confirmed (1)

### F30: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

g2 depends on where a row sits in the joint g1–g3 plane. Rows grouped into four clusters by their g1 and g3 values have g2 values that are more alike within a group than shuffling would give. The link shows up only when g1 and g3 are used together, and it held on the held-out data. The description does not show whether it is a shift in g2's level or in its spread, or what shape the dependence takes.

- origin: focused
- exploration: 122.6 bits saved, p = 3.07e-75
- held-out: 21.2 bits saved, z = 4.04, p = 5.27e-05 (threshold 3.33e-03)

## Failed confirmation (2)

- S26: cluster(k=4,keep=['int', 'cat', 'g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 9.23e-02)
- F27: cluster(k=4,keep=['g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 4.31e-01)
