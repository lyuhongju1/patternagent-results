# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, grouping rows by g3 and g1 together made g2 compress much better than shuffled data. On the held-out part the same test saved some bits, but not enough to count as significant. The pattern could be real but weaker than it first looked, or it could be chance. The data gives no reliable evidence for any link between columns or for any row-order structure. I would need more data to settle whether g2 depends on g3 and g1.

## Confirmed (0)

## Failed confirmation (2)

- F28: cluster(k=3,keep=['g2', 'logn', 'int', 'cat'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1']) (held-out p = 1.78e-01)
- F29: cluster(k=3,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1']) (held-out p = 1.23e-01)
