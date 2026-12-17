# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a clustering on g3, int and g2 that was meant to explain g1, cat and logn, did not hold on the held-out data. The survey and my two follow-up tests found no reliable links between columns and no structure in row order. The data looks like independent columns. This is not proof that nothing is there. I ran few tests, and weak effects could have been missed.

## Confirmed (0)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g1', 'cat', 'logn'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 6.15e-02)
