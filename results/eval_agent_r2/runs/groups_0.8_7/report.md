# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a dependence between g3 and g1, and g3 is also linked to g1 and g2 jointly. The g2-g3 link on its own did not confirm. It was significant in exploration but only marginal on the held-out data. The single-column sort tests for g1, g2 and g3 also did not confirm. logn, int, cat and row order showed no structure.

## Confirmed (3)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 makes g3 noticeably more compressible than when g1 is shuffled. g1 and g3 are linked, and the link held on the held-out data.

- origin: survey
- exploration: 80.0 bits saved, p = 1.74e-35
- held-out: 53.0 bits saved, z = 10.53, p = 5.97e-26 (threshold 1.25e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

This is the same g1-g3 link tested from the other side, by shuffling g3 instead of g1. It gave the same result, so the link does not depend on which column is shuffled. It held on the held-out data.

- origin: focused
- exploration: 80.2 bits saved, p = 3.89e-36
- held-out: 52.9 bits saved, z = 9.63, p = 6.15e-22 (threshold 1.25e-03)

### F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Ordering rows by g3 makes g1 and g2 together more compressible than when they are shuffled as a pair. g3 is therefore linked to g1 and/or g2. The effect was weaker on the held-out data but still held. This test does not say which of the two carries the link.

- origin: focused
- exploration: 94.9 bits saved, p = 1.71e-54
- held-out: 18.3 bits saved, z = 4.29, p = 1.79e-05 (threshold 1.25e-03)

## Failed confirmation (5)

- S3: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 6.81e-03)
- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.55e-01)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.05e-02)
- S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2) (held-out p = 6.91e-03)
- F29: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.10e-02)
