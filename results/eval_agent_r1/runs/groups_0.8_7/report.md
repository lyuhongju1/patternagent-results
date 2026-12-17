# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a dependence of g3 on g1, and on g1 and g2 together. The g2 contribution alone did not confirm, and no direct link between g1 and g2 was seen. cat, int, logn and row order showed no reliable structure. The form of the g1-g3 link is not pinned down, and whether g2 matters beyond g1 is uncertain.

## Confirmed (3)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g3 and g1 are linked. Ordering rows by g1 makes g3 more predictable than when g1 is shuffled. The link held on the held-out data.

- origin: survey
- exploration: 80.0 bits saved, p = 1.74e-35
- held-out: 53.0 bits saved, z = 10.53, p = 5.97e-26 (threshold 1.25e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

The same g1-g3 link seen from the other side. Ordering rows by g3 makes g1 more predictable than when g1 is shuffled. It held on the held-out data.

- origin: focused
- exploration: 72.4 bits saved, p = 1.61e-30
- held-out: 37.2 bits saved, z = 7.53, p = 5.01e-14 (threshold 1.25e-03)

### F30: sort_by(bins=4,by=['g1', 'g2'],keep=['g3']) | permute_column(col=g3)

g3 depends on g1 and g2 together. Grouping rows by both g1 and g2 makes g3 clearly more predictable than a shuffled g3. It held on the held-out data. This is the strongest result. The g2 part is only weakly supported on its own.

- origin: focused
- exploration: 90.4 bits saved, p = 2.68e-54
- held-out: 52.0 bits saved, z = 11.36, p = 6.43e-30 (threshold 1.25e-03)

## Failed confirmation (5)

- S3: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 6.81e-03)
- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.55e-01)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.05e-02)
- S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2) (held-out p = 6.91e-03)
- F28: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2) (held-out p = 1.85e-01)
