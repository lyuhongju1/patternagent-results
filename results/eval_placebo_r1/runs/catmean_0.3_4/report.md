# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. One survey candidate, clustering on the three Gaussian-like columns, did not hold on the held-out part. Follow-up tests on logn with g3 and on int with g2 showed nothing. The data are consistent with independent columns and no row-order structure. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S23: cluster(k=2,keep=['cat', 'logn', 'int'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 1.23e-01)
