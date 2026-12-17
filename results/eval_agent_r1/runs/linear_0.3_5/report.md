# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part showed an apparent link between g3 and g1, and a related cluster result. Neither held on the held-out part, so they are most likely chance findings or features specific to the exploration sample. The data shows no reliable structure in row order, in the categorical columns, or between the numeric columns. This does not rule out weak effects that these tests were too coarse or too few to detect.

## Confirmed (0)

## Failed confirmation (3)

- S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.97e-01)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 8.62e-01)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
