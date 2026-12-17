# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that passed the exploration threshold, a clustering of rows by the integer, category and g1 columns, did not hold on the held-out data. My targeted follow-ups, which looked at whether g2 depends on category, whether g1 relates to logn, and whether g1 relates to g2, also showed nothing. The data looks like independent columns with no row-order structure. This does not rule out weak effects that this sample is too small to detect. Some survey p-values looked inconsistent with their bits saved and z-scores, so I did not rely on them.

## Confirmed (0)

## Failed confirmation (1)

- S23: cluster(k=2,keep=['g3', 'logn', 'g2'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 1.85e-01)
