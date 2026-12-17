# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is a link between g2 and g3, seen from both directions. The g3-g1 link and the single-column sort results did not hold on held-out data. No reliable structure was found involving cat, int, logn or row order.

## Confirmed (2)

### S8: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Ordering rows by g2 makes g3 compress better than when g2 is shuffled. g2 and g3 are linked, and the link held on the held-out data.

- origin: survey
- exploration: 88.6 bits saved, p = 4.19e-43
- held-out: 28.6 bits saved, z = 4.57, p = 4.81e-06 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

Ordering rows by g3 makes g2 compress better than when g2 is shuffled. This is the same g2-g3 link seen from the other direction, and it also held on the held-out data.

- origin: focused
- exploration: 91.5 bits saved, p = 2.45e-47
- held-out: 21.7 bits saved, z = 3.68, p = 2.36e-04 (threshold 1.67e-03)

## Failed confirmation (4)

- S2: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 4.00e-01)
- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.23e-01)
- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.28e-01)
- F29: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 6.15e-01)
