# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was a two-group split of rows by the integer, category and g1 columns that seemed to relate to g2 and g3. It did not hold on the held-out part. The follow-up tests pointed to g2 and g3 together, but those were exploratory and were not confirmed either. The data shows no reliable structure beyond what shuffling produces. That covers links between the column groups and row-order structure. This does not rule out small effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- S23: cluster(k=2,keep=['g3', 'logn', 'g2'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 1.85e-01)
