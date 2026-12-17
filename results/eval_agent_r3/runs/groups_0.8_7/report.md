# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a replicated dependence of g3 on g1. A joint sort by g1 and g2 also replicated, but it is mostly explained by g1. A g2–g3 link did not hold up on held-out data. There is no evidence that logn, int, cat or row order carry structure. The tests only show that a link exists, not its exact form.

## Confirmed (3)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 values line up more smoothly than they do after g1 is shuffled. This means g3 is linked to g1. The finding held on the held-out data.

- origin: survey
- exploration: 80.0 bits saved, p = 1.74e-35
- held-out: 53.0 bits saved, z = 10.53, p = 5.97e-26 (threshold 1.25e-03)

### F27: select(cols=['g1', 'g3']) > sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g3'])

With only g1 and g3 kept, ordering by g1 makes g3 compress better than when g3 is shuffled against g1. This confirms a direct g1–g3 relationship, and it replicated on held-out data.

- origin: focused
- exploration: 80.7 bits saved, p = 1.43e-37
- held-out: 53.0 bits saved, z = 10.57, p = 4.18e-26 (threshold 1.25e-03)

### F29: select(cols=['g1', 'g2', 'g3']) > sort_by(bins=4,by=['g1', 'g2'],keep=['g3']) | permute_columns(cols=['g3'])

Ordering rows by g1 (coarsely binned) and then by g2 makes g3 compress better than when g3 is shuffled. This is consistent with g3 depending on g1. The g2 part of the finding is not separately confirmed. The finding held on held-out data.

- origin: focused
- exploration: 91.2 bits saved, p = 2.26e-41
- held-out: 51.6 bits saved, z = 11.82, p = 3.21e-32 (threshold 1.25e-03)

## Failed confirmation (5)

- S3: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 6.81e-03)
- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.55e-01)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.05e-02)
- S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2) (held-out p = 6.91e-03)
- F28: select(cols=['g2', 'g3']) > sort_by(by=['g2'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 2.44e-02)
