# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate, a clustering of g1, logn and g3 against the other columns, did not hold on the held-out part. The follow-up tests of the weak survey leads (g3 vs cat, g2 vs g1) also found nothing. The data is consistent with independent columns and no row-order structure. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['int', 'cat', 'g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 9.23e-02)
