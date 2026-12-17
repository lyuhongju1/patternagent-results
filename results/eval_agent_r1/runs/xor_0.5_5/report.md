# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate came from the exploration part: g1 appeared linked to clusters built from cat, g3 and g2. It did not hold on the held-out part, so it is most likely a chance result. The data shows no confirmed row-order structure and no confirmed link between columns. This does not rule out weak effects that this sample size could not detect.

## Confirmed (0)

## Failed confirmation (1)

- F27: cluster(k=4,keep=['g1'],on=['cat', 'g3', 'g2']) | permute_columns(cols=['cat', 'g3', 'g2']) (held-out p = 1.00e+00)
