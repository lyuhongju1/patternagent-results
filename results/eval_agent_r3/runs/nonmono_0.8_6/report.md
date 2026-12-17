# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed structure is a strong dependence between g1 and g3, seen from both directions. The weak g2–int lead did not hold on held-out data. There is no evidence of row-order structure, links involving cat or logn, or cluster structure. These tests do not show the form of the g1–g3 relationship, only that it exists.

## Confirmed (3)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

When rows are ordered by g1, the table compresses better than when g1 is shuffled. So g1 is linked to the other columns, and the g1–g3 relationship is the likely source.

- origin: survey
- exploration: 207.4 bits saved, p = 9.17e-23
- held-out: 93.7 bits saved, z = 3.18, p = 1.45e-03 (threshold 1.67e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 much more predictable than it is after g3 is shuffled. g1 and g3 are tightly linked, and the link held on the held-out data.

- origin: survey
- exploration: 231.5 bits saved, p < 1e-300
- held-out: 103.7 bits saved, z = 20.64, p = 1.26e-94 (threshold 1.67e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

The link also shows from the other side. Ordering rows by g1 makes g3 more predictable than it is when g3 is shuffled. So the g1–g3 dependence runs both ways, and it held on the held-out data.

- origin: focused
- exploration: 161.2 bits saved, p = 3.30e-125
- held-out: 25.9 bits saved, z = 5.17, p = 2.30e-07 (threshold 1.67e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S13: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
- F28: sort_by(by=['g2'],keep=['int']) | permute_column(col=int) (held-out p = 9.85e-01)
