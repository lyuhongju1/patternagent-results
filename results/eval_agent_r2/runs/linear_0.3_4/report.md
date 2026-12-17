# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested a link between g1 and g3, and a cluster effect that probably came from the same link. Neither held up on the held-out part, so they may have been chance or specific to the exploration rows. The data show no reliable row-order structure and no reliable dependence on cat, int or logn. The held-out results do not support any of the candidate patterns, so I report none.

## Confirmed (0)

## Failed confirmation (3)

- S13: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.08e-01)
- S25: cluster(k=4,keep=['g1', 'int', 'cat'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 4.00e-01)
- F27: select(cols=['g1', 'g3']) > sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 3.48e-01)
