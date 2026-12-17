# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Two findings held on the held-out data. First, g3 depends on g1. Second, a two-group split on logn, cat and g3 separates rows that differ in int, g2 and g1. The second is probably partly the same g1–g3 link, but I did not separate them. Row order showed no structure. Most other column pairs showed nothing detectable. The sort-by-g3 result and the joint-permutation check of the g1–g3 link did not meet the confirmation bar on held-out data, so they stay unconfirmed. This analysis does not establish the form of the dependence or any cause.

## Confirmed (2)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g3 is linked to g1. When rows are ordered by g1, g3 becomes more compressible than it does when g1 is shuffled. So g3 carries information about g1, which fits a dependence between the two columns such as a correlation or a shift in g3 that follows g1. The test does not say which form the dependence takes.

- origin: survey
- exploration: 65.4 bits saved, p = 4.08e-33
- held-out: 40.0 bits saved, z = 3.08, p = 2.06e-03 (threshold 2.50e-03)

### S24: cluster(k=2,keep=['int', 'g2', 'g1'],on=['logn', 'cat', 'g3']) | permute_columns(cols=['logn', 'cat', 'g3'])

Rows split into two groups based on logn, cat and g3 differ systematically in int, g2 and g1. Shuffling logn, cat and g3 together removes the effect. So some of these three columns are tied to int, g2 or g1. The g3 and g1 relationship may account for part of this, but the test does not show which columns drive it.

- origin: survey
- exploration: 51.6 bits saved, p = 3.72e-08
- held-out: 44.1 bits saved, z = 3.94, p = 8.25e-05 (threshold 2.50e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 1.24e-02)
