# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one real pattern: g1 depends on the joint g3 and g2 values, and this held on held-out data. The data does not show links from cat, int or logn to g3/g2 or g1. It shows no row-order structure. The broader survey result that included cat, logn and int was not confirmed. It was probably driven by g1 alone. The exact form of the g1 dependence (mean shift, spread, or nonlinear) was not identified.

## Confirmed (3)

### F27: cluster(k=4,keep=['g1', 'logn', 'int', 'cat'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Grouping rows by their g3 and g2 values into four clusters makes the remaining columns compress better than when g3 and g2 are shuffled together. The gain appears to come mostly from g1, since the other tests show no link for cat, int or logn.

- origin: focused
- exploration: 529.8 bits saved, p = 1.17e-300
- held-out: 251.3 bits saved, z = 7.87, p = 3.69e-15 (threshold 2.50e-03)

### F29: cluster(k=4,keep=['g1'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2'])

When rows are clustered on g3, cat and g2 together, g1 still compresses better than under a joint shuffle of those columns. This is a weaker version of the g3/g2 to g1 link, and it holds on held-out data.

- origin: focused
- exploration: 85.9 bits saved, p = 8.16e-46
- held-out: 24.9 bits saved, z = 4.01, p = 6.19e-05 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

g1 is strongly tied to the joint position of a row in the g3-g2 plane. Rows grouped into four clusters by g3 and g2 have more predictable g1 values than shuffled rows. This is the cleanest and strongest finding, and it holds on held-out data.

- origin: focused
- exploration: 625.3 bits saved, p < 1e-300
- held-out: 154.7 bits saved, z = 28.69, p = 4.69e-181 (threshold 2.50e-03)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2']) (held-out p = 2.57e-03)
