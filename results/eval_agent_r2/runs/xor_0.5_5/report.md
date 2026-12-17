# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, clustering on g3 and g2 seemed to predict g1 strongly, but this did not hold on the held-out part. The version that also used cat failed there too. So I treat it as a chance result or an artifact of the exploration data, not a real pattern. The survey found nothing else of note. It showed no row-order structure, and no clear links of logn, int or cat to the other columns. The data shows no reliable structure beyond what the shuffles preserve.

## Confirmed (0)

## Failed confirmation (2)

- F27: cluster(k=4,keep=['g1'],on=['cat', 'g3', 'g2']) | permute_columns(cols=['cat', 'g3', 'g2']) (held-out p = 1.00e+00)
- F29: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2']) (held-out p = 1.54e-01)
