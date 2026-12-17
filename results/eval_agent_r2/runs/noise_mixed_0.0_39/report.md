# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate, a cluster structure on g1, g2 and cat that appeared to carry information about g3, int and logn, did not hold up on the held-out part of the data. It was most likely a chance result. The follow-up tests did not pin it to any single column, and none of them cleared the corrected threshold. The data show no evidence of row-order structure, of marginal sort effects, or of reliable links between columns. They do not rule out weak effects that these tests were too underpowered to detect.

## Confirmed (0)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g3', 'int', 'logn'],on=['g2', 'g1', 'cat']) | permute_columns(cols=['g2', 'g1', 'cat']) (held-out p = 8.92e-01)
