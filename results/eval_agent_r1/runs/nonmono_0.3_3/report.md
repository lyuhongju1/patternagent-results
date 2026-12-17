# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. In the exploration part, a link between g1 and g3 looked strong. It did not hold on the held-out part, so it may well be chance. The data may be essentially independent columns with no row-order structure, but this run does not establish that. It only failed to find a pattern that replicates. The weaker leads (row order, cat, g2 with logn) were not significant, so they are not findings.

## Confirmed (0)

## Failed confirmation (2)

- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.00e-01)
